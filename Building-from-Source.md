# Building from Source

## Linux

```bash
make deps      # once: builds a static OpenJPEG into ~/.cache/catre-deps
make catre     # the native binary (links zlib + OpenJPEG)
make catre-static   # fully static, zero-dependency build
```

`make deps` runs `scripts/build-linux-deps.sh`. A system OpenJPEG is used automatically when
it is installed, so on a distro with `libopenjp2-7-dev` you can skip straight to `make catre`.
Override the location with `CATRE_DEPS=/somewhere`, or point `OPENJPEG_INC` / `OPJ_STATIC`
at your own build.

> The dependencies used to live in `/tmp`, which is a tmpfs on many systems: they vanished on
> reboot and the build failed with `openjpeg.h: No such file or directory`. They now go to a
> persistent cache directory.

## Windows binaries (cross-compiled from Linux)

```bash
sudo apt install gcc-mingw-w64-x86-64 gcc-mingw-w64-i686 cmake curl
scripts/build-win-deps.sh     # static zlib + OpenJPEG for both mingw targets
make dist                     # -> dist/{catre-linux-x64,catre-windows-x64.exe,catre-windows-x86.exe}
```

Both dependency scripts write under `~/.cache/catre-deps`.

Portability notes that matter if you touch the code: the `MAXMEM`-sized arrays are `static`
on purpose — as locals they blow Windows' 1 MB default stack (Linux's 8 MB hides it) — and
mingw's `mkdir()` takes one argument, which a shim handles.

## Tests

```bash
python3 -m pytest tests/ -q
```

The suite covers the Python reader/writer and drives the built `catre` binary for the C-only
paths (JPEG2000 encode, Office and PDF whole-file decode, image orientation, and a corrupted
archive that must fail). Tests that need the binary skip cleanly when it isn't built.

## The conformance harness (needs the original engine)

`scripts/engine_matrix.py` runs the *original* engine and `catre` over the same files and
compares bytes. It needs a Wine prefix with the original backends registered — see
[[Reverse Engineering Notes]] — and exits with a clear message where that isn't available.

```bash
scripts/engine_matrix.py --corpus /path/to/files --sample 200 --out matrix.csv
```
