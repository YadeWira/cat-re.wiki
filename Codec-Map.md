# Codec Map

Which codec the engine picks, and the header bytes that record the choice. Everything here was
measured by running the original engine over a corpus and reading what it produced — plus, for
the dispatch table, read straight out of the registry it installs.

## The header bytes

In a member's 28-byte QCF stream header:

| Byte | Meaning |
|---|---|
| `+0x18` | `1` = image member, `0` = stream member |
| `+0x19` | for an image, the **sub-codec**; for a stream, part of the family encoding |
| `+0x1A` | the **`CodecID`** from the registry (see below) |

| `+18 +19 +1A` | What it is | Can we read it? |
|---|---|:--:|
| `00 05 04` | DEFLATE (zlib) — text, binaries, anything generic | ✅ byte-exact |
| `00 00 02` | Office, MSOC21 (`.doc/.xls/.ppt`) | ✅ for the lossless modes |
| `00 00 05` | PDF, PdfProc | ✅ for the whole-file mode |
| `01 01 04` | **JPEG2000** — the only image sub-codec with an `FF4F` codestream | ✅ (lossy by design) |
| `01 02 04` | another engine image codec — GIF, paletted or grayscale PNG | ❌ not JPEG2000 |
| `01 09 04` | the LEAD path — TIFF, some PNG | ❌ third-party |

`catre list -v` prints these as `deflate`, `office`, `office-ps`, `pdf-proc`, `image-jp2`,
`image-x`, `lead-cmp`.

## The dispatch table is in the registry

`IMGCMP.dll` looks codecs up under `HKLM\SOFTWARE\QuikCAT\CODEC\1\{CLSID}` (hence its error
string *"Can't find proper decompressor for EngineID=%i"*). The installer declares the whole
format→codec assignment there:

| `CodecID` | DLL | Class | Declared extensions |
|:--:|---|---|---|
| **2** | `MSOC21.dll` | QuikCAT MSOffice Document Compression Class v.2.1 | doc, xls, ppt |
| **4** | `CODEC4.dll` | QuikCAT Image Compression Class v.4.0 | bmp, gif, jpeg/jpg, png, txt, htm/html, tif |
| **5** | `PdfProc.dll` | CAT PDF Document Compression Class | pdf |

`CODEC4` carries **Kakadu** statically (its `kdu_*` symbols) and loads the **LEADTOOLS** filters
dynamically (`lfbmp13n`, `lfgif13n`, `Lfpng13n`, `LFCMP13n`, `ltkrn13n`, …) — which is where the
`0x02` and `0x09` image sub-codecs live, and why they are out of scope.

## Structural codecs have a lossless mode

Both MSOC21 (per-stream) and PdfProc have several modes. One of them simply stores
`zlib(whole original file)` inside the structural payload — those members come back
**byte-exact**, and `catre` decodes them by scanning the payload for a zlib stream and
accepting the inflate only when it yields exactly the recorded original size.

The other modes hold an intermediate model of the document (Office) or a custom-coded body
(sparse `.xls`, structural PDF). They are opaque — and, measured, the engine does not restore
those files byte-exact either. See [[Cloning Status]].

## Gotchas worth knowing

- **PNG is not consistently routed.** With identical pixel content, a BMP always goes to
  JPEG2000, while one PNG went to the LEAD path and a photographic PNG of the same size went to
  JPEG2000. Same IHDR, same dimensions. The rule behind that choice is **unresolved** and
  documented as an open question.
- **TIFF does not go to JPEG2000** — it takes DEFLATE or the LEAD path, despite what early notes
  in this project claimed.
- **PNG/GIF/BMP are recompressed lossily** by the original product when they take the image
  path. Use `--store` in `catre` when you need them bit-exact.
- **Alpha lives outside the codestream.** An RGBA source makes the engine write the alpha
  channel in its own block *before* the JPEG2000 codestream, so the codestream does not start
  at the usual offset. `catre` finds it by marker and validates the SIZ dimensions.
