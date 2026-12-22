# fnt4-tool

FNT4 font extract/repack/rebuild tool. Ported from [konosuba_py](https://github.com/lzhhzl/about-shin/tree/main/konosuba_py).

## Usage

### Extract

```bash
fnt4-tool extract input.fnt output_dir
```

### Repack

```bash
fnt4-tool repack input_dir output.fnt
```

### Rebuild

```bash
fnt4-tool rebuild input.fnt output.fnt source_font.ttf -q 4
```

#### Rebuild options

- `-s`/`--size`: Font size in pixels. If not specified, auto-calculated from original FNT (ascent + descent)
- `-q`/`--quality`: Quality factor. Renders at higher resolution then downsamples with Lanczos filter. Higher = cleaner edges but slower. Recommended: 2-4. Default: 1 (no supersampling)
- `--letter-spacing`: Letter spacing pixels. Default: 0
- `--texture-padding`: Texture padding pixels. If not specified, auto-calculated from original FNT (mipmap level)
- `-c`/`--config`: Rebuild config from a toml file. See [config.toml](examples/config.toml) for an example.

##### Glyph replacement

If the character you're using isn't in the fnt, you can specify a `[replace]` section in the [config.toml](examples/config.toml) to `replace` characters in the FNT4 font to different characters in the source TTF/OTF font for glyph replacement.

If you are using [shin-translation-tools](https://github.com/DCNick3/shin-translation-tools), you can use the [shin-tools/mapping_tool.py](https://github.com/nini22P/shin-tools/blob/main/mapping_tool.py) script to automatically generate a mapping toml file and a new mapped CSV file from the CSV file.

## Compatibility

This tool has been tested and confirmed to work with the following titles and FNT versions.

| Title ID         | Platform | Game Title                                             | FNT Version |
| :--------------- | :------- | :----------------------------------------------------- | :---------- |
| SLPM-66913       | PS2      | **ひぐらしのなく頃に祭 カケラ遊び**              | FNT V0      |
| PCSG00462        | PSV      | **いろとりどりのセカイ WORLD’S END -RE:BIRTH-** | FNT4 V0    |
| PCSG00517        | PSV      | **ひぐらしのなく頃に粋**                         | FNT4 V0    |
| PCSG00761        | PSV      | **この青空に約束を―**                           | FNT4 V0     |
| PCSG00901        | PSV      | **アストラエアの白き永遠 -White Eternity-**      | FNT4 V1     |
| PCSG01284        | PSV      | **メイキング＊ラバーズ**                         | FNT4 V0     |
| 0100D8500EE14000 | NS       | **D.C.4 ～ダ・カーポ4～**                        | FNT4 V1     |
| 0100F6A00A684000 | NS       | **ひぐらしのなく頃に奉**                         | FNT4 V1     |

## Build

```bash
cargo build --release
```

## Test

```bash
cargo test
```

## Thanks

Thanks to the following projects for their work:

- [konosuba_py](https://github.com/lzhhzl/about-shin/tree/main/konosuba_py)
- [shin-translation-tools](https://github.com/DCNick3/shin-translation-tools)
