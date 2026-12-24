# font

纯 Lin 实现的 TrueType（`glyf`/`loca`）字体解析、字形轮廓提取与抗锯齿软件光栅化库。零第三方依赖、零 FFI（无 `std.ffi` / `@Extern` / `@Link`），所有畸形或截断输入均返回结构化 `FontError` 而不 panic。

## 特性

- **TrueType `glyf`/`loca` 轮廓**：支持简单字形与复合字形（缩放、2×2 仿射变换、点附着、嵌套深度上限 8 与循环检测）。
- **`cmap` format 4 / format 12**：同时存在时优先使用 format 12（完整 Unicode），缺失时回退 format 4；未映射码点返回字形 ID `0`。
- **核心度量与命名表**：解析 `head.unitsPerEm`、`hhea`、`hmtx`、`maxp` 及可选 `name`（UTF-16BE → UTF-8）。
- **确定性抗锯齿光栅化**：二次贝塞尔曲线自适应细分（0.25 px 容差）、半开 y 区间非零环绕填充、4×4 子像素采样与 `maxGlyphBitmapPx` 尺寸上限。
- **安全边界校验**：严格验证 sfnt magic、表目录越界、`cmap` 段/组范围、`loca` 单调性与复合字形循环；`src/raster.lin` 的 `SetLen` 紧接全量覆盖或清零（附 `// SAFETY:` 契约）。

## 安装

```bash
lin add lin-community/font
```

需要 Lin `>=0.21.0`。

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
	let bm = match f.RasterizeCodepoint('A' as U32, 32.0) {
		.Ok(b) => b
		.Err(e) => {
			Println("raster error: " + e.ToString())
			return 1
		}
	}
	Println(f.FamilyName() + " " + bm.width.ToString() + "x" + bm.height.ToString())
	0
}
```

## 测试与基准

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

代码 Apache-2.0（详见 [LICENSE](LICENSE)）；测试字体 `testdata/NotoSans-Regular.ttf` 遵循 SIL OFL 1.1（详见 `testdata/OFL.txt`）。
