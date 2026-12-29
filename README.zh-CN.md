# font

[English](README.md) | 简体中文

纯 Lin 实现的 TrueType（`glyf`/`loca`）字体解析、字形轮廓提取与抗锯齿软件光栅化库。零第三方依赖、零 FFI（无 `std.ffi` / `@Extern` / `@Link`），所有畸形或截断输入均返回结构化 `FontError` 而不 panic。

## 特性

- **TrueType `glyf`/`loca` 轮廓**：支持简单字形与复合字形（缩放、2×2 仿射变换、点附着、嵌套深度上限 8 与循环检测）。
- **`cmap` format 4 / format 12**：同时存在时优先使用 format 12（完整 Unicode），缺失时回退 format 4；未映射码点返回字形 ID `0`。
- **核心度量与命名表**：解析 `head.unitsPerEm`、`hhea`、`hmtx`、`maxp` 及可选 `name`（UTF-16BE → UTF-8）。
- **确定性抗锯齿光栅化**：二次贝塞尔曲线自适应细分（0.25 px 容差）、半开 y 区间非零环绕填充、4×4 子像素采样与 `maxGlyphBitmapPx` 尺寸上限。
- **零稳态分配复用工作区（`0.1.6`）**：提供调用方持有的 `RasterWorkspace`（`New`/`WithCapacity`/`Clear`）与 `Font.RasterizeGlyphInto(glyphId, emPx, var ws, var out)`，复用扁平轮廓、边表、交点、区间与行缓冲，预计算斜率并使用原地活跃边扫描与堆排序。
- **安全边界校验**：严格验证 sfnt magic、表目录越界、`cmap` 段/组范围、`loca` 单调性与复合字形循环；`src/raster.lin` 的 `SetLen` 紧接全量覆盖或清零（附 `// SAFETY:` 契约）。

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

空闲机串行实测 `lin bench . --samples 5 --time 200ms`（Lin `0.21.3`，`aarch64-macos`，`0.1.5` → `0.1.6`）：

| 基准项 | 优化前中位耗时 | 优化后中位耗时 | 变化 | B/op（前→后） | allocs/op（前→后） |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchFontParse` | 52.6 us | 46.4 us | -11.8% (1.13x) | 135 B → 135 B | 4 → 4 |
| `BenchCmapLookupMixed` | 11.7 us | 10.8 us | -7.7% | 0 B → 0 B | 0 → 0 |
| `BenchGlyphMetrics` | 6.5 us | 6.5 us | 0% | 0 B → 0 B | 0 → 0 |
| `BenchGlyphOutlineA` | 19.2 us | 16.9 us | -12.0% (1.14x) | 2.1 KB → 2.1 KB | 22 → 22 |
| `BenchRasterizeA32` | 90.0 us | 79.1 us | -12.1% (1.14x) | 4.0 KB → 4.1 KB | 32 → 32 |
| `BenchRasterizeCodepointG48` | 205.6 us | 142.2 us | -30.8% (1.45x) | 9.9 KB → 11.6 KB | 32 → 32 |
| `BenchRasterizeGlyphIntoA32` *（新增）* | - | 66.3 us | 较旧 A32 快 1.36x | 1.3 KB | 17 |
| `BenchRasterizeGlyphIntoG48` *（新增）* | - | 128.0 us | 较旧 G48 快 1.61x | 2.4 KB | 17 |
| `BenchRasterizeAsciiRun24` *（新增）* | - | 4.0 ms | 新增 | 141.7 KB | 1499 |
| `BenchRasterizeGlyphIntoComplex64` *（新增）* | - | 890.2 us | 新增 | 13.4 KB | 95 |

说明：`RasterizeGlyphInto` 已消除稳态阶段全部临时光栅化缓冲与输出缓冲分配（单字形 `32 → 17` allocs/op，A32 `4.0 KB → 1.3 KB`，G48 `9.9 KB → 2.4 KB`）；剩余 `17` allocs/op 来自逐字形 `ParseRawGlyph` 轮廓解析（详见「已知限制」）。

## 已知限制

- 仅支持 TrueType `glyf`/`loca`（不支持 CFF/OTF、可变字体、彩色字体、GSUB/GPOS 整形或 BiDi）。
- 当前 `ParseRawGlyph` 仍会按字形分配临时轮廓列表（后续版本可扩展 `RawGlyph` 复用池）。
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
