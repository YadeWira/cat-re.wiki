# Legal & Patents

This is an independent, interoperability-focused reimplementation. Notes below are **due
diligence, not legal advice** — consult a lawyer for anything that matters to you.

## The "CAT" patents have expired

"CAT" stands for *Cellular Automata Transform*, invented by Olurinde E. Lafe and originally
assigned to QuikCAT.com, Inc. The core patents — e.g.
[US6400766B1](https://patents.google.com/patent/US6400766B1/en) and
[US6456744B1](https://patents.google.com/patent/US6456744B1/en) (both filed 2000-04-18), the
CAT-encryption patent [US5677956A](https://patents.google.com/patent/US5677956A/en) (1995), and
the Miliki audio patent (2001) — were all filed between 1995 and 2001. US utility patents run
20 years from filing, so the family has lapsed; the two main ones are listed as *"Expired – Fee
Related"*, anticipated expiration **2020-04-18**. QuikCAT itself went through Chapter 11, its IP
was sold off, and the patents were abandoned for non-payment of maintenance fees.

## This clone does not even use CAT

Despite the product's "CAT" branding, the engine's own compression is **DEFLATE** (zlib 1.1.3)
and **JPEG2000** — both public. `catre` implements exactly those, via zlib and OpenJPEG. No
cellular-automata transform is implemented, so the CAT patents would not read on this code even
if they were still alive.

## What is deliberately out of scope

The **LEADTOOLS** image codecs (`LFCMP13n` and the filters `CODEC4` loads) are **LEAD
Technologies'** intellectual property — no public specification, no open decoder, and LEADTOOLS
is still a sold product today. Reimplementing them is off-limits here, unlike the expired
QuikCAT patents. Note that `QCLf.dll` is QuikCAT's *license* module, not that codec.

## Trademarks

Names like *Choshuku*, *QuikCAT*, *Miliki* and *CAT* may have been trademarks (likely
abandoned). This project references them **descriptively**, to say what it interoperates with,
and does not present itself as the original product or use its branding.

## No proprietary code is redistributed

The original DLLs, installer and manual are kept out of the repository. Everything published is
either our own reverse-engineered code, public-domain vendored code (`stb_image`), or
redistributable test fixtures (Apache POI sample documents).

## License

MIT.
