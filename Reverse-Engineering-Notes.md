# Reverse Engineering Notes

How the format was recovered, what was verified against binaries, and how to reproduce the
original engine as an **oracle** you can measure against.

## Documents in the repository

| File | What it is |
|---|---|
| [`docs/QCF_FORMAT_SPEC.md`](https://github.com/YadeWira/cat-re/blob/main/docs/QCF_FORMAT_SPEC.md) | The implementable spec. Start here |
| [`docs/RE_verified.md`](https://github.com/YadeWira/cat-re/blob/main/docs/RE_verified.md) | Findings **verified against the binaries** (objdump/Ghidra, with addresses) and against real archives. §10 is the engine-vs-`catre` byte-exactness matrix; §11 the fidelity ceiling |
| `docs/RE_notes.md`, `docs/SUMMARY.md` | The early passes. Kept for history, with their disproven claims marked |
| `docs/LINUX_PORT.md` | The older `libcat` port and its backend matrix |

Two claims from the early notes turned out to be **wrong** and are corrected in place: Office is
standard **zlib 1.1.3**, not a proprietary "MS-OFFCRYP"; and **TIFF does not go to JPEG2000**.

## Method

- `objdump -d` for instruction-level checks; Ghidra headless for the decompiled C of key
  functions. Load base `0x10000000`; every claim in `RE_verified.md` cites an address.
- **Ground truth beats reading code**: real `.qcf` samples were captured by driving the original
  DLLs under Wine, and the format was then validated by *writing* archives the original engine
  accepts.
- **Differential measurement**: `scripts/engine_matrix.py` runs engine and clone over the same
  corpus and compares bytes, including what the engine restores from its own archives. Several
  things nobody suspected surfaced that way — a whole image codec, the PDF structural payload,
  and an image orientation bug that had survived five releases because our own round-trip
  flipped twice.

## Reproducing the engine as an oracle (Wine)

The engine is 32-bit COM. In a Wine prefix:

1. Copy the original DLLs into `system32` (core engine, compression backends, LEADTOOLS, and
   `unicows`).
2. `regsvr32` the backends: `MStream`, `CODEC4`, `IMGCMP`, `PdfProc`, `MSOC21`, `QCArch`.
   Without this, `CompressFile` writes only a header and directory and returns `E_FAIL` — which
   looks like a bug and isn't.
3. Drive it with the harnesses in `harness/`: `sfa.c` compresses
   (`sfa.exe <src> <dest.qcf> <quality> <name>`), `dec.c` decompresses. Build with
   `i686-w64-mingw32-gcc -municode -mconsole -lole32 -loleaut32 -luuid`.

The COM path: coclass `QCQuikArch` `{7F0B34D0-D90A-49E9-9212-31349D545F4B}` →
`QueryInterface(IQCSingleFileArch {F1FE45A8-9619-45F0-ACE3-11C3F14E32BA})` → `CompressFile`
(dispid 1) and `DecompressFile` (dispid 2).

The original DLLs are **not** redistributed with this project.

## Multi-file: solved

Repeated `CompressFile` overwrites rather than appends, and the public `Compress` entry point
needs an `IQCEnum` the engine rejects in subtle ways. The multi-item layout was instead
recovered from a real 5-file archive and a nested-folder one, then implemented — and the
original engine decompresses multi-file archives that `catre` writes. The COM recipe for
*producing* multi-file archives through the engine is documented in `RE_verified.md` §8.5.1 for
the record, but it is no longer needed.

## Two products, one engine

"Miliki Super Compressor Pro" and "Choshuku 超圧縮" are the same **QuikArchive 1.2.3.14** engine
under different branding: the compression DLLs are byte-identical between the two distributions
(`CODEC4`, `IMGCMP`, `MSOC21`, `MStream`, `PdfProc`, `ZipDLL`, `UnzDLL`); only the UI/shell layer
differs. `catre` reads and writes either one's `.qcf`.
