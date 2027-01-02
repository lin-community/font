# font

[English](README.md) | 简体中文

纯 Lin 实现的 TrueType（`glyf`/`loca`）字体解析、字形轮廓提取与抗锯齿软件光栅化库。零第三方依赖、零 FFI（无 `std.ffi` / `@Extern` / `@Link`），所有畸形或截断输入均返回结构化 `FontError` 而不 panic。

## 特性

- **TrueType `glyf`/`loca` 轮廓**：支持简单字形与复合字形（缩放、2×2 仿射变换、点附着、嵌套深度上限 8 与循环检测）。
- **`cmap` format 4 / format 12**：同时存在时优先使用 format 12（完整 Unicode），缺失时回退 format 4；未映射码点返回字形 ID `0`。
- **核心度量与命名表**：解析 `head.unitsPerEm`、`hhea`、`hmtx`、`maxp` 及可选 `name`（UTF-16BE → UTF-8）。
- **确定性抗锯齿光栅化**：二次贝塞尔曲线自适应细分（0.25 px 容差）、半开 y 区间非零环绕填充、4×4 子像素采样与 `maxGlyphBitmapPx` 尺寸上限。
- **真·零稳态分配复用工作区（`0.1.8`）**：提供调用方持有的 `RasterWorkspace`（`New`/`WithCapacity`/`Clear`）与 `Font.RasterizeGlyphInto(glyphId, emPx, var ws, var out)`，将简单/复合字形解析、曲线扁平化、边表、交点、行缓冲与输出覆盖率全部复用，稳态实测 **`0 B / 0 allocs`**。
- **3 通道 MSDF 距离场生成（`0.2.0`，`src/msdf.lin`）**：基于轮廓锐角边着色（`MAGENTA`/`CYAN`/`YELLOW`）与伪距离精修、精确非零环绕符号判定，以及可复用 `MsdfWorkspace`（`Font.GenerateMsdfInto`，稳态实测 **`0 B / 0 allocs`**）。
- **确定性系统/CJK 回退链（`0.2.0`，`src/fallback.lin`）**：提供 `ScriptHint`、`ClassifyScript`、`UnicodeRange`（`CjkCoverageRanges`/`LatinCoverageRanges`）、`DefaultSystemCjkOrder` 与 `FallbackChain`（`Resolve`/`ResolveInto` 稳态 **`0 B / 0 allocs`**），按脚本/区间亲和优先路由并确定性回退。
- **零 `unsafe` 安全边界校验**：严格验证 sfnt magic、表目录越界、`cmap` 段/组范围、`loca` 单调性与复合字形循环；`src/` 全目录零 `unsafe`、零 FFI。

## 安装

```bash
lin add lin-community/font
```

需要 Lin `>=0.22.0`。

## 快速上手

```lin
import font
import std.fs

pub fun Main() -> I64 {
	let data = match fs.ReadBytes("testdata/NotoSans-Regular.ttf") {
		.Ok(b) => b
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
	var ws = font.RasterWorkspace.New()
	var cov: List[U8] = []
	let bm = match f.RasterizeGlyphInto(f.GlyphId('A' as U32), 32.0, var ws, var cov) {
		.Ok(b) => b
		.Err(e) => {
			Println("raster error: " + e.ToString())
			return 1
		}
	}
	Println(f.FamilyName() + " " + bm.width.ToString() + "x" + bm.height.ToString() + " bytes=" + cov.Len().ToString())
	0
}
```

> 说明：`RasterizeGlyphInto` 将覆盖率字节直接写入调用方 `out` 并返回 `coverage: []` 的 `GlyphBitmap` 以避免二次拷贝；如需独立拥有 `coverage`，继续调用 `Rasterize` / `RasterizeCodepoint`。`RasterWorkspace` 不可跨线程共享，多线程请每协程各自持有。

## 性能基线（Performance Baselines）

在官方 `Lin 0.22.0-rc.1`（`aarch64-macos`，`0 unsafe` 纯 Lin）下实测 `lin bench --opt speed --samples 5 --time 200ms .`：

| 基准项 | `0.1.7` -> `0.1.8` 中位耗时 | 提速 | B/op（前→后） | allocs/op（前→后） |
| :--- | ---: | ---: | ---: | ---: |
| `BenchFontParse` | 25.2 µs -> **24.3 µs** | 1.04x | 133 B → 93 B | 4 → 4 |
| `BenchCmapLookupMixed` | 10.3 µs -> **7.4 µs** | **1.39x** | 0 B → 0 B | 0 → 0 |
| `BenchGlyphMetrics` | 1.9 µs -> **1.8 µs** | 1.06x | 0 B → 0 B | 0 → 0 |
| `BenchGlyphOutlineA` | 4.3 µs -> **4.3 µs** | 1.00x | 2.1 KB → 2.5 KB | 22 → 24 |
| `BenchRasterizeA32` | 28.9 µs -> **22.2 µs** | **1.30x** | 4.1 KB → 4.0 KB | 32 → 25 |
| `BenchRasterizeCodepointG48` | 58.0 µs -> **44.6 µs** | **1.30x** | 11.5 KB → 11.0 KB | 32 → 25 |
| `BenchRasterizeGlyphIntoA32` | 26.2 µs -> **19.2 µs** | **1.36x** | 1.3 KB → **0 B** | 17 → **0** |
| `BenchRasterizeGlyphIntoG48` | 55.1 µs -> **39.0 µs** | **1.41x** | 2.4 KB → **0 B** | 17 → **0** |
| `BenchRasterizeAsciiRun24` | 1.7 ms -> **1.2 ms** | **1.42x** | 142.6 KB → **0 B** | 1,507 → **0** |
| `BenchRasterizeGlyphIntoComplex64` | 380.2 µs -> **270.3 µs** | **1.41x** | 13.8 KB → **0 B** | 98 → **0** |

### `0.2.1` S 级基线（`Lin 0.22.0`，`aarch64-macos`）

实测命令：`lin bench --opt speed --time 120ms --samples 5 .`（`0 unsafe`，纯 Lin）：

| 基准项 | 中位数 | 均值 | B/op | allocs/op |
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

说明：`0.1.8` 移除 `src/raster.lin` 中全部 3 处 `unsafe` 块实现 `0 unsafe`，并通过工作区扁平字形解析与自顶向下区间 span-fill 光栅化，在全部 4 项 `RasterizeGlyphInto` 基准（含复合字形 `é` 与 95 字形 ASCII 连续渲染）上实现 **`0 B / 0 allocs`**。

## 已知限制

- 仅支持 TrueType `glyf`/`loca`（不支持 CFF/OTF、可变字体、彩色字体、GSUB/GPOS 整形或 BiDi）。
- 忽略 `head.checkSumAdjustment` 与表校验和；`maxGlyphBitmapPx` 默认 `512`（硬上限 `4096`），`emPx` 上限 `1,000,000`。

## 测试与基准

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

代码 Apache-2.0（详见 [LICENSE](LICENSE)）；测试字体 `testdata/NotoSans-Regular.ttf` 遵循 SIL OFL 1.1（详见 `testdata/OFL.txt`）。
