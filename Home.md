# cat-re — Choshuku / CAT reverse engineering

A from-scratch, free reimplementation of the `.qcf` (QCM) archiver shipped in 2003 as
**Choshuku Professional (超圧縮)** by SOURCENEXT / QuikCAT Technologies — and, under a
different brand, as **Miliki Super Compressor Pro** (same QuikArchive engine).

`catre` reads and writes the real format with no original DLLs: DEFLATE, lossy JPEG2000
images, Office (MSOC21) and PDF (PdfProc) members, single file, multi-file and nested
folders. The original engine decompresses what `catre` writes, and vice versa.

```bash
catre compress photos/ notes.doc -o backup.qcf
catre list backup.qcf -v
catre extract backup.qcf -o ./restored/
```

## Where to go

| Page | What's in it |
|---|---|
| **[[Quick Start]]** | Download a binary, every command and flag, the Python front-end |
| **[[Building from Source]]** | Dependencies, `make deps`, Windows cross-builds |
| **[[Cloning Status]]** | How complete this is — measured against the original engine, not asserted |
| **[[Codec Map]]** | Which codec the engine picks for which input, and the header bytes that say so |
| **[[QCF Format]]** | The container: header, member streams, central directory, folders |
| **[[Benchmarks]]** | Real compression ratios per format, with the caveats that matter |
| **[[Reverse Engineering Notes]]** | How the format was recovered, and how to reproduce the engine as an oracle |
| **[[Legal]]** | Expired CAT patents, trademarks, why this clone is on solid ground |

## Status at a glance

- **Container**: 100 % — read + write, single/multi/folders, validated against the engine.
- **DEFLATE**: 100 %. **JPEG2000 images**: ~99 % (PSNR-calibrated; byte-exactness is impossible
  across encoders — the original uses Kakadu, we use OpenJPEG).
- **Office and PDF**: every member the *original software* can restore exactly, `catre` restores
  exactly too. The members we skip are ones the original does not restore either — it re-encodes
  the document. See [[Cloning Status]] for the measurement.
- **Out of scope**: the LEADTOOLS image codecs (a third party's IP, still sold today).

> **Note on sources.** This wiki is the reading material. The specification of record lives in
> the repository under `docs/` (`QCF_FORMAT_SPEC.md`, `RE_verified.md`), versioned alongside the
> code that implements it; the pages here link into it rather than duplicating it.
