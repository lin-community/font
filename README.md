# font

English | [简体中文](README.zh-CN.md)

Pure-Lin TrueType (`glyf`/`loca`) font parser, glyph outline extractor, and anti-aliased software rasterizer for the [Lin](https://github.com/linlang-dev/lin) language. Zero third-party dependencies, zero FFI (`std.ffi`/`@Extern`/`@Link`-free), fully deterministic, and safe on malformed or truncated input (returns typed `FontError` values instead of panicking).

纯 Lin 实现的 TrueType 字体解析与抗锯齿光栅化库：支持 `glyf`/`loca` 简单及复合字形、`cmap` format 4/12、`head`/`hhea`/`hmtx`/`maxp`/`name` 表，零第三方依赖、零 FFI，解析/光栅化全部返回 `FontError` typed error。

## Features / 特性

- **TrueType `glyf`/`loca` outlines**: simple glyphs (flags, repeat flags, short/long/delta x/y coordinates, on/off-curve points, implied on-curve midpoints) and composite glyphs with `ARG_1_AND_2_ARE_WORDS`, `ARGS_ARE_XY_VALUES`, `WE_HAVE_A_SCALE`, `MORE_COMPONENTS`, `WE_HAVE_AN_X_AND_Y_SCALE`, `WE_HAVE_A_TWO_BY_TWO`, point attachment, depth limit 8, and cycle detection.
- **`cmap` format 4 (BMP) and format 12 (full Unicode)**: format 12 is preferred when both exist, with format 4 fallback; missing mappings return glyph id `0` (`.notdef`).
- **Core metrics**: `head.unitsPerEm`, `hhea` ascender/descender/lineGap, `hmtx` advanceWidth/leftSideBearing (including the trailing-LSB array), `maxp.numGlyphs`, and `name` nameID 1/2 decoded from UTF-16BE to UTF-8 (family/style names).
- **Deterministic anti-aliased rasterizer**: adaptive quadratic-curve flattening to 0.25 px tolerance, scanline nonzero-winding fill with half-open y edges, 4x4 subpixel coverage, `maxGlyphBitmapPx` bound check.
- **Strict validation**: sfnt magic (`0x00010000` or `'true'`), required table directory bounds, table-length checks, `cmap` segment/group range checks, `loca` monotonic/in-bounds checks, composite cycle/depth limits.
- **3-channel MSDF generator (`0.2.0`, `src/msdf.lin`)**: Chlumsky-style signed edge coloring (`MAGENTA`/`CYAN`/`YELLOW`) with sharp-corner pseudo-distance refinement, exact nonzero-winding interior sign, `MsdfOptions` / `MsdfBitmap` / `MsdfMedianU8`, and reusable `MsdfWorkspace` (`Font.GenerateMsdfInto`, `0 B / 0 allocs` in steady state).
- **Deterministic system/CJK fallback chain (`0.2.0`, `src/fallback.lin`)**: `ScriptHint`, `ClassifyScript`, `UnicodeRange` (`CjkCoverageRanges`, `LatinCoverageRanges`), `DefaultSystemCjkOrder`, and `FallbackChain` (`Resolve` / `ResolveInto` at `0 B / 0 allocs`) with script/range affinity routing before insertion-order fallback.
- **Test data licensing**: `testdata/NotoSans-Regular.ttf` is unmodified Noto Sans Regular under the SIL Open Font License 1.1 (`testdata/OFL.txt`), plus a truncated `testdata/malformed.ttf` sample; see [Test data](#test-data--测试数据).

## Installation / 安装

```bash
lin add lin-community/font
```

or add it to `lin.toml`:

```toml
[dependencies]
"lin-community/font" = ">=0.2.1"
```

Then fetch:

```bash
lin fetch
```

## Quick Start / 快速开始

```lin
import font
import std.fs

pub fun Main() -> I64 {
	let data = match fs.ReadBytes("testdata/NotoSans-Regular.ttf") {
		.Ok(bytes) => bytes
		.Err(e) => {
			Println("read error: " + e.ToString())
			return 1
		}
	}
	let f = match font.Font.Parse(data, font.FontOptions{}) {
		.Ok(v) => v
		.Err(e) => {
			Println("parse error: " + e.ToString())
			return 1
		}
	}
	Println("family=" + f.FamilyName() + " style=" + f.StyleName())
	Println("unitsPerEm=" + f.UnitsPerEm().ToString())

	var ws = font.RasterWorkspace.New()
	var cov: List[U8] = []
	let bm = match f.RasterizeGlyphInto(f.GlyphId('A' as U32), 32.0, var ws, var cov) {
		.Ok(b) => b
		.Err(e) => {
			Println("raster error: " + e.ToString())
			return 1
		}
	}
	Println("A bitmap " + bm.width.ToString() + "x" + bm.height.ToString() +
		" left=" + bm.left.ToString() + " top=" + bm.top.ToString() +
		" advancePx=" + bm.advancePx.ToString() + " bytes=" + cov.Len().ToString())
	0
}
```

## API Overview / API 概览

All public types live in the package module (`import font`); methods are available on values.

### Errors and options

- `FontErrorKind`: `BadMagic`, `UnsupportedTable`, `Truncated`, `BadCmap`, `BadGlyf`, `BadComposite`, `GlyphNotFound`, `TooLarge`, `InvalidConfig`.
- `FontError { kind: FontErrorKind; message: String }` with `FontError.New(kind, message)` and `ToString()`.
- `FontOptions { unitsPerEmHint: I64 = 0; maxGlyphBitmapPx: I64 = 512 }`:
  - `unitsPerEmHint`: `0` disables the check; nonzero must equal `head.unitsPerEm` or `Parse` returns `InvalidConfig`.
  - `maxGlyphBitmapPx`: allowed bitmap width/height cap; must be in `1..=4096` (`InvalidConfig` otherwise); a glyph larger than the cap returns `TooLarge`.

### Structures

- `GlyphMetrics { advanceWidth: I64; leftSideBearing: I64 }` — font units.
- `GlyphOutline { contours: List[List[struct(F64, F64)]]; xMin: I64; yMin: I64; xMax: I64; yMax: I64 }` — flattened closed polygons in font units. The closing edge from the last point to the first is implicit; the first point is not repeated. Each contour is flattened from quadratic segments with tolerance 0.25 font units. Bounding box values come from the glyph header.
- `GlyphBitmap { width: I64; height: I64; left: I64; top: I64; advancePx: I64; coverage: List[U8] }` — `coverage` is row-major top-to-bottom `width * height` bytes in `0..=255` (empty when produced by `RasterizeGlyphInto`, which writes bytes directly into the caller's `out` buffer).
- `RasterWorkspace` — caller-owned reusable scratch workspace for zero-steady-state-allocation glyph rasterization (`RasterWorkspace.New()`, `RasterWorkspace.WithCapacity(maxEdges: I64, maxWidth: I64)`, `Clear(var self)`). Create one instance per thread/worker; never share across threads.

### `Font` methods

- `Font.Parse(data: List[U8], opts: FontOptions) -> Font ! FontError` — validates magic, required tables (`head`/`hhea`/`hmtx`/`maxp`/`cmap`/`loca`/`glyf`), table bounds, `loca` offsets, and supported `cmap`; parses optional `name`. Whole-file checksums (including `head.checkSumAdjustment`) are **not** verified. The caller must not mutate `data` after a successful parse (the parsed `Font` reads from the shared immutable byte list).
- `UnitsPerEm()`, `Ascent()`, `Descent()`, `LineGap()`, `FamilyName()`, `StyleName()`.
- `GlyphId(codepoint: U32) -> U32` — `cmap` format 12 first (if present), then format 4; returns `0` when unmapped.
- `GlyphMetricsOf(glyphId: U32) -> GlyphMetrics ! FontError` — `GlyphNotFound` for out-of-range ids.
- `GlyphOutlineOf(glyphId: U32) -> GlyphOutline ! FontError` — flattened outline and header bounding box; composite cycles/depth errors report `BadComposite`.
- `Rasterize(glyphId: U32, emPx: F64) -> GlyphBitmap ! FontError`.
- `RasterizeGlyphInto(glyphId: U32, emPx: F64, var ws: RasterWorkspace, var out: List[U8]) -> GlyphBitmap ! FontError` — clears and fills caller-provided `out` with `width * height` coverage bytes while reusing `ws` scratch buffers; returns metadata with `coverage: []` to avoid copying (`out` is cleared on empty glyphs or errors).
- `RasterizeCodepoint(codepoint: U32, emPx: F64) -> GlyphBitmap ! FontError` — resolves via `GlyphId` (unmapped codes rasterize glyph `0`).

### Coordinate and rasterization conventions

- **Font space**: TrueType units with y pointing **up**; scale `s = emPx / unitsPerEm`.
- **Bitmap origin**: y points **down**; `left = floor(xMin * s)` is the left bitmap column relative to the baseline origin (`+x` right); `top = ceil(yMax * s)` is the distance in pixels from the baseline up to the top bitmap edge (`+y` up). Bitmap row `r` covers font-pixel band `[top - r - 1, top - r]`; the baseline is at bitmap row index `top` (when present). `width = ceil(xMax * s) - floor(xMin * s)`, `height = top - floor(yMin * s)`.
- **Advance**: `advancePx = round(advanceWidth * s)` (round half away from zero).
- **Curves**: only quadratic TrueType segments (on/off-curve points with implied midpoints) exist in `glyf`; raster curves are adaptively subdivided with tolerance 0.25 px (flatness criterion `|2C - P0 - P1| / 4 <= 0.25`).
- **Fill**: nonzero winding scanline fill; edges use half-open y intervals `[minY, maxY)`; intersections are sorted by x. Each pixel is sampled at 4x4 subpixel centers `x + (i + 0.5) / 4`, `y + (j + 0.5) / 4`; coverage is `round(hits * 255 / 16)` (`(hits * 255 + 8) / 16`).
- **Empty glyphs**: glyphs with no contours (e.g. space) return `width = 0`, `height = 0`, `left = 0`, `top = 0`, `coverage = []`, while `advancePx` is still computed from `hmtx`.
- **No `core.math.Sqrt` dependency**: the rasterizer uses only basic arithmetic and truncating conversions.

### Error mapping notes

- Missing required tables and unsupported table formats (e.g. invalid `unitsPerEm` range or `indexToLocFormat`) → `UnsupportedTable`.
- Any read past the input/table bounds → `Truncated`.
- Malformed `cmap` header/segments/groups or supported subtable offset outside the `cmap` table but inside the file → `BadCmap`; no supported `cmap` subtable → `UnsupportedTable`.
- Malformed simple glyph records / `loca` monotonicity → `BadGlyf`; `loca` entries or glyph table offsets beyond `glyf` → `Truncated`.
- Composite nesting > 8 levels, cycles, invalid component glyph ids, malformed component records → `BadComposite`.
- Unsupported sfnt magic (including `OTTO`/CFF OpenType) → `BadMagic`.

## Test data / 测试数据

- **`testdata/NotoSans-Regular.ttf`** — unmodified Noto Sans Regular:
  - Source: <https://github.com/notofonts/notofonts.github.io/raw/main/fonts/NotoSans/hinted/ttf/NotoSans-Regular.ttf>
  - License: **SIL Open Font License 1.1**; copyright 2022 The Noto Project Authors (<https://github.com/notofonts/latin-greek-cyrillic>). The full license text is included as `testdata/OFL.txt` (copied from <https://github.com/google/fonts/raw/main/ofl/notosans/OFL.txt>).
  - SHA-256: `478c558ea716033cd60c03438f628dfa75694dcf6b5f6d505a2f05fd2b4f3823`
  - Used for parser/rasterizer golden tests: `unitsPerEm = 1000`, `cmap` format 4 + format 12, simple and composite glyphs (`A`, `g`, space, `é`).
- **`testdata/malformed.ttf`** — first 256 bytes of `NotoSans-Regular.ttf` (truncated table directory/tables), used as the corrupted-font sample test.
- See `testdata/README.md` for the short provenance note.

## Performance / 性能

- **100% safe pure Lin (`0 unsafe`)**: zero FFI, zero `unsafe` blocks across all `src/*.lin`.
- Zero-copy parsing: the shared `List[U8]` input is viewed as `Slice[U8]` everywhere internally; sfnt table tags are compared as packed 32-bit integers, and `name` table UTF-16BE decoding runs only for the winning family/style records.
- `.rodata` tables: coverage quantization uses a `const COVERAGE_TABLE: Slice[U8]` lookup table (no runtime multiply/divide per pixel).
- `@NoGC` hot helpers: table reads (`PeekU16`/`PeekU32`/`PeekI16`, endian readers), CMAP format 4/12 binary-search lookups over validated segments, raster rounding, and coverage quantization avoid GC safepoints.
- True zero-steady-state-allocation workspace rasterizer (`0.1.8`): `ParseRawGlyphFlatInto` decodes simple and composite glyphs (with in-place affine transform and O(1) point attachment) directly into `RasterWorkspace`'s flat scratch buffers; `FlattenFlatContoursInto` writes into flat `ws.flatPts`/`ws.contourLens`; `RasterFillCoverageInto` runs a 100%-safe top-to-bottom active-edge sweep with exact 4x subpixel interval span-fill and direct sequential `out.Push`, achieving **`0 B / 0 allocs`** in steady state across simple, composite, and full ASCII-run rasterization.

## Performance Baselines / 性能基线

Measured with official `Lin 0.22.0-rc.1` on `aarch64-macos` (`0 unsafe`, pure Lin):

```bash
lin bench --opt speed --samples 5 --time 200ms .
```

| Benchmark | `0.1.7` -> `0.1.8` Median | Speedup | B/op (`0.1.7` -> `0.1.8`) | allocs/op (`0.1.7` -> `0.1.8`) |
| :--- | ---: | ---: | ---: | ---: |
| `BenchFontParse` | 25.2 µs -> **24.3 µs** | 1.04x | 133 B -> 93 B | 4 -> 4 |
| `BenchCmapLookupMixed` | 10.3 µs -> **7.4 µs** | **1.39x** | 0 B -> 0 B | 0 -> 0 |
| `BenchGlyphMetrics` | 1.9 µs -> **1.8 µs** | 1.06x | 0 B -> 0 B | 0 -> 0 |
| `BenchGlyphOutlineA` | 4.3 µs -> **4.3 µs** | 1.00x | 2.1 KB -> 2.5 KB | 22 -> 24 |
| `BenchRasterizeA32` | 28.9 µs -> **22.2 µs** | **1.30x** | 4.1 KB -> 4.0 KB | 32 -> 25 |
| `BenchRasterizeCodepointG48` | 58.0 µs -> **44.6 µs** | **1.30x** | 11.5 KB -> 11.0 KB | 32 -> 25 |
| `BenchRasterizeGlyphIntoA32` | 26.2 µs -> **19.2 µs** | **1.36x** | 1.3 KB -> **0 B** | 17 -> **0** |
| `BenchRasterizeGlyphIntoG48` | 55.1 µs -> **39.0 µs** | **1.41x** | 2.4 KB -> **0 B** | 17 -> **0** |
| `BenchRasterizeAsciiRun24` | 1.7 ms -> **1.2 ms** | **1.42x** | 142.6 KB -> **0 B** | 1,507 -> **0** |
| `BenchRasterizeGlyphIntoComplex64` | 380.2 µs -> **270.3 µs** | **1.41x** | 13.8 KB -> **0 B** | 98 -> **0** |

### `0.2.1` S-Tier Baselines (`Lin 0.22.0`, `aarch64-macos`)

Measured with `lin bench --opt speed --time 120ms --samples 5 .` (`0 unsafe`, pure Lin):

| Benchmark | Median | Mean | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchFontParse` | **36.3 us** | 37.7 us | **0 B** | **0** |
| `BenchCmapLookupMixed` | **8.8 us** | 8.8 us | **0 B** | **0** |
| `BenchGlyphMetrics` | **2.0 us** | 2.0 us | **0 B** | **0** |
| `BenchRasterizeGlyphIntoA32` | **17.4 us** | 33.5 us | **0 B** | **0** |
| `BenchRasterizeGlyphIntoG48` | **48.2 us** | 58.3 us | **0 B** | **0** |
| `BenchRasterizeAsciiRun24` | **1.2 ms** | 1.3 ms | **0 B** | **0** |
| `BenchMsdfGlyphIntoA24` | **439.4 us** | 478.9 us | **0 B** | **0** |
| `BenchMsdfGlyphIntoG32` | **1.8 ms** | 1.9 ms | **0 B** | **0** |
| `BenchFallbackResolveMixed64` | **23.7 us** | 25.4 us | **0 B** | **0** |

Note: `0.1.8` removes all 3 `unsafe` blocks from `src/raster.lin` while achieving true **`0 B / 0 allocs`** across all four `RasterizeGlyphInto` benchmarks (including composite glyphs like `é` and 95-glyph ASCII runs).

## Development / 开发与测试

Requires `lin = ">=0.22.0"`:

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

Tests use only `std.fs`/`std.testing` in `src/font_test.lin` and `src/font_workspace_test.lin`; benchmarks live in `src/font_bench_test.lin`. Non-test sources are pure Lin (only `core.bits` is imported) with no FFI.

## Known Limitations / 已知限制

Per spec 14 GF-D3 and `font` 0.1.0 scope:

- **TrueType `glyf` only**: no CFF/CFF2/`OTTO` (OpenType PostScript) fonts, and no `.ttc` collections. Only sfnt magic `0x00010000` / `'true'`.
- **No shaping/layout**: no GSUB/GPOS, kerning, ligatures, complex script shaping, Arabic/Indic joins, or BiDi. Text layout belongs to the separate `text` package.
- **No color or bitmap fonts**: no `CBDT`/`CBLC`/`COLR`/`CPAL`/`sbix`/`SVG ` tables.
- **No variable fonts**: no `fvar`/`gvar`/`avar`/`HVAR`/`MVAR` support (default instance outlines only via static `glyf` data).
- **MSDF scope (`0.2.0`)**: 3-channel MSDF operates on flattened TrueType contours (not analytic quadratic Bezier roots); no font subsetting/compilation.
- **No network loading**: callers supply the complete font byte buffer; `Font.Parse` does not fetch files.
- **Checksums ignored**: `head.checkSumAdjustment` and sfnt table checksums are not verified.
- **Limited `cmap` support**: only platform 3 encoding 1/0 format 4 and platform 3 encoding 10 format 12; formats 0/2/6/8/10/13/14 and other platform records are ignored. Platform 3 format 6-only fallback fonts are unsupported.
- **Limited `glyf` composite flags**: `ROUND_XY_TO_GRID`, `USE_MY_METRICS`, `OVERLAP_COMPOUND`, `SCALED_COMPONENT_OFFSET`, and `UNSCALED_COMPONENT_OFFSET` are ignored (translation is applied directly after component transform); instructions/hints are ignored; only quadratic curves are flattened (TrueType `glyf` has no cubic curves).
- **No `post` glyph names** or other optional tables; only `head`/`hhea`/`hmtx`/`maxp`/`cmap`/`loca`/`glyf` plus best-effort `name` nameID 1/2 (platform 3/0 UTF-16BE).
- **Name decoding is best-effort**: malformed optional `name` records are skipped and missing family/style names return `""`.
- **Outline tolerance is fixed**: `GlyphOutlineOf` flattens curves at 0.25 font units; it is not pixel-size aware (use `Rasterize` for 0.25 px tolerance rendering).
- **Bitmap size caps**: each bitmap dimension is capped by `FontOptions.maxGlyphBitmapPx` (default 512, hard max 4096); `emPx` is capped at `1,000,000` (`TooLarge` above that).
- **Lowercase/F64 math**: `advancePx` uses round-half-away-from-zero via basic arithmetic; `coverage` is 8-bit quantized from 16 samples per pixel (not analytic coverage).
- **Deterministic, no global mutable state**: `Font` values copy metadata and share the immutable input byte list; `RasterWorkspace` is caller-owned per worker and not shared across threads.

## License / 许可证

Apache-2.0. See [LICENSE](LICENSE). Test font data is licensed under SIL OFL 1.1; see `testdata/OFL.txt`.
