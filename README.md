# font

Pure-Lin TrueType (`glyf`/`loca`) font parser, glyph outline extractor, and anti-aliased software rasterizer for the [Lin](https://github.com/linlang-dev/lin) language. Zero third-party dependencies, zero FFI (`std.ffi`/`@Extern`/`@Link`-free), fully deterministic, and safe on malformed or truncated input (returns typed `FontError` values instead of panicking).

纯 Lin 实现的 TrueType 字体解析与抗锯齿光栅化库：支持 `glyf`/`loca` 简单及复合字形、`cmap` format 4/12、`head`/`hhea`/`hmtx`/`maxp`/`name` 表，零第三方依赖、零 FFI，解析/光栅化全部返回 `FontError` typed error。

## Features / 特性

- **TrueType `glyf`/`loca` outlines**: simple glyphs (flags, repeat flags, short/long/delta x/y coordinates, on/off-curve points, implied on-curve midpoints) and composite glyphs with `ARG_1_AND_2_ARE_WORDS`, `ARGS_ARE_XY_VALUES`, `WE_HAVE_A_SCALE`, `MORE_COMPONENTS`, `WE_HAVE_AN_X_AND_Y_SCALE`, `WE_HAVE_A_TWO_BY_TWO`, point attachment, depth limit 8, and cycle detection.
- **`cmap` format 4 (BMP) and format 12 (full Unicode)**: format 12 is preferred when both exist, with format 4 fallback; missing mappings return glyph id `0` (`.notdef`).
- **Core metrics**: `head.unitsPerEm`, `hhea` ascender/descender/lineGap, `hmtx` advanceWidth/leftSideBearing (including the trailing-LSB array), `maxp.numGlyphs`, and `name` nameID 1/2 decoded from UTF-16BE to UTF-8 (family/style names).
- **Deterministic anti-aliased rasterizer**: adaptive quadratic-curve flattening to 0.25 px tolerance, scanline nonzero-winding fill with half-open y edges, 4x4 subpixel coverage, `maxGlyphBitmapPx` bound check.
- **Strict validation**: sfnt magic (`0x00010000` or `'true'`), required table directory bounds, table-length checks, `cmap` segment/group range checks, `loca` monotonic/in-bounds checks, composite cycle/depth limits.
- **Test data licensing**: `testdata/NotoSans-Regular.ttf` is unmodified Noto Sans Regular under the SIL Open Font License 1.1 (`testdata/OFL.txt`), plus a truncated `testdata/malformed.ttf` sample; see [Test data](#test-data--测试数据).

## Installation / 安装

```bash
lin add lin-community/font
```

or add it to `lin.toml`:

```toml
[dependencies]
"lin-community/font" = "0.1.1"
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
	Println("unitsPerEm=" + I64ToString(f.UnitsPerEm()))

	let bm = match f.RasterizeCodepoint('A' as U32, 32.0) {
		.Ok(b) => b
		.Err(e) => {
			Println("raster error: " + e.ToString())
			return 1
		}
	}
	Println("A bitmap " + I64ToString(bm.width) + "x" + I64ToString(bm.height) +
		" left=" + I64ToString(bm.left) + " top=" + I64ToString(bm.top) +
		" advancePx=" + I64ToString(bm.advancePx))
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
- `GlyphBitmap { width: I64; height: I64; left: I64; top: I64; advancePx: I64; coverage: List[U8] }` — `coverage` is row-major top-to-bottom `width * height` bytes in `0..=255`.

### `Font` methods

- `Font.Parse(data: List[U8], opts: FontOptions) -> Font ! FontError` — validates magic, required tables (`head`/`hhea`/`hmtx`/`maxp`/`cmap`/`loca`/`glyf`), table bounds, `loca` offsets, and supported `cmap`; parses optional `name`. Whole-file checksums (including `head.checkSumAdjustment`) are **not** verified. The caller must not mutate `data` after a successful parse (the parsed `Font` reads from the shared immutable byte list).
- `UnitsPerEm()`, `Ascent()`, `Descent()`, `LineGap()`, `FamilyName()`, `StyleName()`.
- `GlyphId(codepoint: U32) -> U32` — `cmap` format 12 first (if present), then format 4; returns `0` when unmapped.
- `GlyphMetricsOf(glyphId: U32) -> GlyphMetrics ! FontError` — `GlyphNotFound` for out-of-range ids.
- `GlyphOutlineOf(glyphId: U32) -> GlyphOutline ! FontError` — flattened outline and header bounding box; composite cycles/depth errors report `BadComposite`.
- `Rasterize(glyphId: U32, emPx: F64) -> GlyphBitmap ! FontError`.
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

- Zero-copy parsing: the shared `List[U8]` input is viewed as `Slice[U8]` everywhere internally; table tags are 4-byte `.rodata` byte-slice constants compared with slice equality.
- `.rodata` tables: coverage quantization uses a `const Array[U8, 17]` lookup table (no runtime multiply/divide per pixel).
- `@NoGC` hot helpers: table reads (`PeekU16`/`PeekU32`/`PeekI16`, endian readers), CMAP format 4/12 lookups, raster rounding, and coverage quantization avoid GC safepoints.
- `cmap` lookup: format 12 binary search and sorted format 4 binary search over validated segments (with a linear fallback for legacy non-strict tables).
- Allocation-light outlines: adaptive flattening avoids temporary scaled/re-sequenced point lists; composite transform+translation runs in one pass for XY offsets.
- Rasterizer: edges precomputed once per glyph, intersections/intervals stored in flat value lists, monotonic interval pointer scan for 4x4 subpixels, preallocated coverage/row-hit buffers (`WithCapacity` + `SetLen`).

## Development / 开发与测试

Official Lin 0.20.0 gates:

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

Tests use only `std.fs`/`std.testing` in `src/font_test.lin`; benchmarks live in `src/font_bench_test.lin` (`@Bench` covering parse, CMAP lookup, metrics, outline, and raster paths). Non-test sources are pure Lin (only `core.bits` is imported) with no FFI.

## Known Limitations / 已知限制

Per spec 14 GF-D3 and `font` 0.1.0 scope:

- **TrueType `glyf` only**: no CFF/CFF2/`OTTO` (OpenType PostScript) fonts, and no `.ttc` collections. Only sfnt magic `0x00010000` / `'true'`.
- **No shaping/layout**: no GSUB/GPOS, kerning, ligatures, complex script shaping, Arabic/Indic joins, or BiDi. Text layout belongs to the separate `text` package.
- **No color or bitmap fonts**: no `CBDT`/`CBLC`/`COLR`/`CPAL`/`sbix`/`SVG ` tables.
- **No variable fonts**: no `fvar`/`gvar`/`avar`/`HVAR`/`MVAR` support (default instance outlines only via static `glyf` data).
- **No SDF/MSDF rendering** (planned for 0.2) and no font subsetting/compilation.
- **No network loading**: callers supply the complete font byte buffer; `Font.Parse` does not fetch files.
- **Checksums ignored**: `head.checkSumAdjustment` and sfnt table checksums are not verified.
- **Limited `cmap` support**: only platform 3 encoding 1/0 format 4 and platform 3 encoding 10 format 12; formats 0/2/6/8/10/13/14 and other platform records are ignored. Platform 3 format 6-only fallback fonts are unsupported.
- **Limited `glyf` composite flags**: `ROUND_XY_TO_GRID`, `USE_MY_METRICS`, `OVERLAP_COMPOUND`, `SCALED_COMPONENT_OFFSET`, and `UNSCALED_COMPONENT_OFFSET` are ignored (translation is applied directly after component transform); instructions/hints are ignored; only quadratic curves are flattened (TrueType `glyf` has no cubic curves).
- **No `post` glyph names** or other optional tables; only `head`/`hhea`/`hmtx`/`maxp`/`cmap`/`loca`/`glyf` plus best-effort `name` nameID 1/2 (platform 3/0 UTF-16BE).
- **Name decoding is best-effort**: malformed optional `name` records are skipped and missing family/style names return `""`.
- **Outline tolerance is fixed**: `GlyphOutlineOf` flattens curves at 0.25 font units; it is not pixel-size aware (use `Rasterize` for 0.25 px tolerance rendering).
- **Bitmap size caps**: each bitmap dimension is capped by `FontOptions.maxGlyphBitmapPx` (default 512, hard max 4096); `emPx` is capped at `1,000,000` (`TooLarge` above that).
- **Lowercase/F64 math**: `advancePx` uses round-half-away-from-zero via basic arithmetic; `coverage` is 8-bit quantized from 16 samples per pixel (not analytic coverage).
- **Deterministic single-threaded**: no global mutable state, no concurrency primitives; `Font` values copy metadata and share the immutable input byte list.

## License / 许可证

Apache-2.0. See [LICENSE](LICENSE). Test font data is licensed under SIL OFL 1.1; see `testdata/OFL.txt`.
