# EVA明体简体 (Eva-Ming-SC)

A simplified Chinese font based on Matisse EB (Matisse Pro), the iconic typeface used in the Neon Genesis Evangelion series. The font was created by extracting glyphs from the original and training a zi2zi-JiT model to generate the full GB2312 character set (6763 characters).

<p align="center">
  <img src="sample/wordcloud_eva_ming.png" width="800" alt="Eva Ming Wordcloud Sample">
</p>

## Production

All characters are generated in 256x256 resolution, traced with Potrace then compiled with FontForge.

## Samples

### Comparison with 思源宋体Heavy (Source Han Serif Heavy)

<p align="center">
  <img src="sample/horizontal_comparison.png" alt="Horizontal Comparison">
</p>

<p align="center">
  <img src="sample/vertical_comparison.png" width="30%" alt="Vertical Comparison">
</p>

### Rare Characters

![Rare Characters](sample/rare_chars.png)

## Font Files

Font files are located in the `data/` directory:

- `Eva-Ming-SC-v0.1.otf` - OpenType format

## Installation

Download the OTF file from the `data/` directory and double-click to install.

## Known Limitations

- Character 个 (U+4E2A) was unable to be correctly generated, so Source Han Serif's glyph is used instead.

## License

CC BY-NC 4.0 License - See [LICENSE](LICENSE) for details. This project is for scientific research and personal use
only; commercial use please contact original FOT Matisse Pro author.
