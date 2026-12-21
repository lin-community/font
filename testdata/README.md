# Test data

## `NotoSans-Regular.ttf`

- Source: <https://github.com/notofonts/notofonts.github.io/raw/main/fonts/NotoSans/hinted/ttf/NotoSans-Regular.ttf>
- License: SIL Open Font License 1.1 (see `OFL.txt`), Copyright 2022 The Noto Project Authors (https://github.com/notofonts/latin-greek-cyrillic)
- SHA-256: `478c558ea716033cd60c03438f628dfa75694dcf6b5f6d505a2f05fd2b4f3823`
- Used for parser/rasterizer golden tests (unitsPerEm 1000, TrueType `glyf`/`loca`, cmap format 4 + format 12, simple and composite glyphs).

The font is redistributed unmodified under the SIL Open Font License, Version 1.1.
`OFL.txt` is copied from <https://github.com/google/fonts/raw/main/ofl/notosans/OFL.txt>.

## `malformed.ttf`

First 256 bytes of `NotoSans-Regular.ttf` (truncated table directory / tables); used as the corrupt-font sample.
