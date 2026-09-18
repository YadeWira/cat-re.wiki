# The `.qcf` Format

A short tour. The **specification of record** is
[`docs/QCF_FORMAT_SPEC.md`](https://github.com/YadeWira/cat-re/blob/main/docs/QCF_FORMAT_SPEC.md)
in the repository — implementable, with every claim marked as validated or not, and versioned
with the code that implements it.

## Shape

Despite the extension, a `.qcf` is a **`QCM` container**: several member streams followed by a
central directory. Little-endian throughout.

```
[QCM header 8B] [member stream #1] [member stream #2] ... [central directory, root "TOP"]
```

- **QCM header**: magic `QCM\x01`, then the central-directory offset minus 4.
- **Member stream**: a 28-byte `QCF\x01` header, an extended header (the engine stores the
  first letter of the file name there — yes, really), then the compressed payload. Stream 1
  sits at `+0x08` with no length prefix; streams 2..N each carry a 4-byte chunk size.
- **Central directory**: a `TOP` root record followed by one record per item, each with a
  parent pointer, the member's stream offset, type (`0x02` file, `0x00` folder), a DOS
  datetime, the original size, and a UTF-8 name.

Folders are records without a stream; full paths are reconstructed by following parent
pointers up to `TOP`. There is **no CRC and no timestamp in the stream header** — the date
lives only in the directory.

## How exact is our writer?

Byte-identical to the engine's own output for the DEFLATE path, **except the two DOS datetime
DWORDs** in the directory (the compression time). The Office whole-file path adds three bytes
of a constant tail in the MSOC21 header, which the engine writes differently and does not
validate. The original engine decompresses `catre`'s archives — single file, multi-file and
nested folders alike.

## Codecs

Selected per input by the engine at compression time and recorded in three header bytes — see
[[Codec Map]]. In short: DEFLATE for generic data, JPEG2000 for images (lossy), MSOC21 for
Office, PdfProc for PDF, and the LEADTOOLS filters for TIFF and some PNG.

## Images

A member's payload is a 26-byte wrapper (width, height, bpp, and the quality parameter) followed
by a raw JPEG2000 codestream — unless the source had an alpha channel, in which case the alpha
sits in its own block in between. The codestream is **bottom-up**: its first row is the bottom
row of the picture, because the engine feeds the codec a Windows DIB.

`lQuality` (0–100) is not a quantizer: it drives Kakadu's PCRD rate allocator, i.e. it is a
**quality target**, so output size tracks image content. `catre` reproduces it with OpenJPEG as
a PSNR target calibrated to the engine's measured curve (q0 ≈ 26.7 dB … q100 ≈ 32.2 dB).

## Driving the original engine

The engine is COM: coclass `QCQuikArch`, interface `IQCSingleFileArch`, with `CompressFile` and
`DecompressFile`. It needs its backends registered — that recipe, and the Wine harness that
automates it, are in [[Reverse Engineering Notes]].
