# Benchmarks

Real `catre` runs, one sample per format the original CAT/Choshuku highlighted. **Ratio =
compressed ÷ original** (lower is better). Sizes measured with `stat`, not estimated.
Re-measured with v1.5.

## Image super-compression — the flagship feature

Lossy JPEG2000, by `-q`. A 628 KB photographic JPEG (643,154 B):

| `-q` | `.qcf` | Ratio | Saved |
|:--:|--:|:--:|:--:|
| 100 (default) | 134,990 B | 21.0 % | 79 % |
| 75 | 108,250 B | 16.8 % | 83 % |
| 50 | 84,413 B | 13.1 % | 87 % |
| 25 | 65,673 B | 10.2 % | 90 % |
| 10 | 55,579 B | 8.6 % | 91 % |

Since v1.2 the encoder is **PSNR-targeted (content-adaptive)**, calibrated against the original
engine's own quality→PSNR curve, so output size tracks image content the way the real engine
does. (A fixed-bitrate target — the pre-v1.2 approach — inflated smooth images up to ~8×.)

## Per format

| Format | Codec | Original | `.qcf` | Ratio | Lossless? | Note |
|---|---|--:|--:|:--:|:--:|---|
| `.doc` (Word) | office (MSOC21) | 27,136 B | 5,836 B | **21.5 %** | ✅ | great |
| `.xls` (Excel) | office (MSOC21) | 17,408 B | 4,014 B | **23.1 %** | ✅ | great |
| `.txt` | deflate | 20,000 B | 134 B | **0.7 %** | ✅ | repetitive text |
| `.jpg` (photo) | image-jp2 | 643,154 B | *per `-q`* | 9–21 % | ❌ lossy | table above |
| `.png` | image-jp2 | 324,108 B | 2,567 B | 0.8 % | ❌ **lossy** | smooth diagram → tiny |
| `.pdf` | deflate | 112,246 B | 104,989 B | 93.5 % | ✅ | already compressed |
| `.gif` (small) | deflate | 4,545 B | 4,308 B | 94.8 % | ✅ | JPEG2000 would grow it, so it's stored |

## Caveats — read these before trusting a ratio

- **Images are recompressed with *lossy* JPEG2000 by default.** For a PNG or diagram you need
  bit-exact, pass `--store` (lossless DEFLATE instead).
- **Already-compressed data barely shrinks.** PDF (93.5 %) and a small GIF (94.8 %) are near the
  floor. It no longer *grows*, though: since v1.3 an image is only kept as JPEG2000 when that
  actually beats DEFLATE — that same GIF was 227 % in v1.2.
- **`-q` is the lever.** The "super-compression" headline is photographic JPEG at low or medium
  quality, and Office documents: there the savings are 60–90 %.
- **Office ratios are on binary `.doc/.xls/.ppt`**, which compress beautifully because of their
  padding and redundancy. Don't extrapolate to `.docx` (already a ZIP).
