# Quick Start

## Get a binary

`catre` ships as **zero-dependency static binaries** — no DLLs, no runtime, nothing to install.
Grab one from the [Releases](https://github.com/YadeWira/cat-re/releases) page:

| Platform | File | Notes |
|---|---|---|
| Linux x64 | `catre-linux-x64` | static; `ldd` says "not a dynamic executable" |
| Windows x64 | `catre-windows-x64.exe` | tested on Windows 7 SP1 x64 (build 7601) |
| Windows x86 | `catre-windows-x86.exe` | 32-bit; runs on x86 and x64 Windows |

Verify the download against `SHA256SUMS.txt`. On Linux, `chmod +x catre-linux-x64` — GitHub
strips the executable bit from release assets.

## Commands

They mirror the original software: `compress`/`c`, `add`/`a`, `delete`/`d`, `extract`/`x`,
`list`/`l`, `info`/`i`, `test`/`t`. The 2003 product could add to and delete from an archive
through its explorer; `add` and `delete` are those operations.

```bash
catre compress file.txt mydir/ -o out.qcf      # files and folders (native folder records)
catre compress photo.png -o out.qcf -q 50      # images -> JPEG2000, quality 0-100
catre add out.qcf notes.txt pics/              # add to (or replace in) an existing archive
catre delete out.qcf notes.txt old/            # remove members; a folder takes its contents
catre list out.qcf -v                          # sizes, ratio, codec, date
catre extract out.qcf -o ./restored/           # folders restored; images decoded to PNG
catre extract out.qcf -o ./just/ -m notes.txt  # only the members you name
catre info out.qcf                             # container and codec details
catre test out.qcf                             # decode every member and verify it
```

`list` shows folder records too, with a trailing `/` — an archive can hold empty folders, and
they are restored on extract.

`add` and `delete` rewrite the archive **from the stored streams**, never from decoded
data — so a member in a codec only the original engine can decode (per-stream Office, LEAD
images, structural PDF) survives the operation byte-for-byte. Empty folders survive a
round-trip too: they exist in the format as folder records, and both sides of the tool
now honour them.

## Flags

| Flag | What it does |
|---|---|
| `-o, --output` | output archive (compress) or directory (extract) |
| `-m, --members` | extract only these members; naming a folder takes its contents |
| `-q, --quality N` | JPEG2000 **target PSNR** for images, 0–100 (q0 ≈ 26.7 dB … q100 ≈ 32.2 dB, calibrated against the original engine). Lossy; default 100 |
| `--store` | no special codecs — store everything with lossless DEFLATE. Use it for PNGs and diagrams you need bit-exact |
| `--no-image` | don't JPEG2000-encode images (still uses Office/DEFLATE) |
| `-v, --verbose` | per-member detail |
| `-p / --no-progress` | force or disable the progress bar (auto-detected from the terminal) |
| `-V, --version`, `-h, --help` | the usual |

Images that would *grow* under JPEG2000 fall back to DEFLATE automatically, so a small GIF
never comes out bigger than it went in.

## What `test` actually does

It decodes every member it claims to verify — JPEG2000 through OpenJPEG, Office and DEFLATE
through zlib — and a member in a codec only the original engine can decode is reported as
**skipped**, never as OK. (Before v1.5 it reported OK for members it never touched, so a
corrupted image passed. See the [changelog](https://github.com/YadeWira/cat-re/blob/main/CHANGELOG.md).)

## Reading images the original engine wrote

`catre` decodes the engine's own JPEG2000 members, including ones whose source had an alpha
channel (the engine stores the alpha in a separate block, so the codestream isn't where a naive
reader looks). The picture is recovered; the transparency is not — that block uses a coder we
have not decoded. Members in the engine's other image codecs are identified and skipped; see
[[Codec Map]].

> **Row order (v1.6).** The engine's codestream is bottom-up. `catre` v1.0–v1.5 wrote and read
> rows top-down, so pictures exchanged with the original program came out mirrored. Fixed in
> v1.6 — but images written by v1.0–v1.5 carry the old order and extract upside down under
> newer versions. Re-create those archives if it matters.

## The Python front-end

```bash
python3 -m qcf_tool.catre list archive.qcf -v
python3 -m qcf_tool.catre extract archive.qcf -o out/
```

```bash
python3 -m qcf_tool.catre compress dir/ -o out.qcf
python3 -m qcf_tool.catre add out.qcf notes.txt
python3 -m qcf_tool.catre delete out.qcf notes.txt
```

It parses every codec and decompresses the ones that need no image library — DEFLATE, Office
whole-file, the lossless modes of Office per-stream and PDF — hands an image member back as a
raw JPEG2000 codestream, and skips what only the original engine can decode. Since v1.9 it has
`add` and `delete` too, with the same rule as the C tool: existing members are carried over by
copying their stored stream, so a member it cannot decode survives byte-for-byte. It writes
folders as real folder records (empty ones included). It **writes** only DEFLATE, though: the
JPEG2000 and Office encoders are C-only. Useful when you want a dependency-free reader in
Python.

## The older C library

`libcat/` + `cat-tool` are an earlier port kept for reference (`make`, `make test`). The
maintained tool is `catre`.
