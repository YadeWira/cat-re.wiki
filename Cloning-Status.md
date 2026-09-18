# Cloning Status

Two answers, because the denominator matters: **≈90 % of the engine, ≈60 % of the full desktop
product**. And one better question underneath both.

## The question that actually matters

"How much do we decode?" is the wrong metric. The right one is **how much is recoverable at
all** — including by the original software. `scripts/engine_matrix.py` measures it: it
compresses with the engine, decompresses **with the engine**, and compares against the input,
alongside what `catre` does with the same archives.

Over **31 real Office documents** (`.doc`/`.xls`/`.ppt` from a 36,000-file corpus):

| | engine restores exactly | engine does **not** |
|---|:--:|:--:|
| **`catre` restores exactly** | **22** | 0 |
| **`catre` skips** | **0** | **9** |

**Zero real gaps.** Every member `catre` skips is one the *original software* returns altered:
it re-encodes the document rather than storing it (a 66 KB `.xls` comes back as 85 KB with
58,355 differing bytes; a 420 KB `.ppt` with 355,328). Cloning that mode would reproduce the
engine's damage, not your file — which is why it is off the roadmap, now for a measured reason
instead of an assumed one.

PDF has the same shape: the mode the engine restores exactly is the one `catre` decodes
(since v1.7). For the opaque image sub-codecs, both sides are lossy.

A random **250-file sample** of the same corpus: 248 members took the DEFLATE path, and every
one was byte-exact in both directions.

## Engine and format

| Component | Status | Notes |
|---|:--:|---|
| QCM container — single / multi / nested folders | ✅ **100 %** | read + write; the original engine decodes our output |
| DEFLATE codec (generic, text, ZIP) | ✅ **100 %** | standard zlib |
| JPEG2000 image codec (read + write, `-q`) | ✅ **~99 %** | PSNR-targeted, calibrated to the engine's quality→PSNR curve. Byte-exactness is impossible across encoders (Kakadu vs OpenJPEG), but quality and size track the engine |
| Office MSOC21 — whole-file mode | ✅ **100 %** | read + write, engine-validated |
| Office MSOC21 — per-stream modes | 🟡 **at the ceiling** | the lossless mode decodes byte-exact; the structural ones are skipped — and the engine does not restore those either (table above) |
| PDF (`PdfProc`) | 🟡 **at the ceiling** | whole-file mode decodes byte-exact (v1.7); structural mode skipped, and again the engine does not restore it |
| Image sub-codecs `0x02` / `0x09` | ❌ **out of scope** | not JPEG2000; they live in the LEADTOOLS filters that `CODEC4` loads. Third-party IP, still sold today. Lossy on both sides anyway |
| **Engine overall** | **~90 %** | everything needed to read/write `.qcf` for files, images, folders, Office and PDF |

## Full product

| Layer | Status | Notes |
|---|:--:|---|
| Compression engine + `.qcf` format | ✅ **~90 %** | above |
| CLI (`compress`/`extract`/`list`/`info`/`test`) | ✅ **100 %** | functional equivalent of the original operations |
| GUI application | ❌ **0 %** | out of scope — this is a CLI/format tool |
| Shell integration (context menu, Explorer preview) | ❌ **0 %** | `QCShExt` / `QCShView` / `QCArchUI` |
| **Full product overall** | **~60–65 %** | the gap is the Windows UI layer (intentionally excluded) plus the third-party codecs |

As a `.qcf` archiving library and tool, the clone is essentially complete. As a *Windows desktop
application with its GUI*, the entire visual layer is a different project.

Full measurements and method: `docs/RE_verified.md` §11 in the repository.
