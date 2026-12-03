# The World Today: 3 December 2026

A pure Python (standard library only) program that draws a broadsheet-style
poster summing up the world news of Thursday, 3 December 2026, and writes it
as a 1024x1024 PNG.

## Quickstart

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

That writes `out/entry.png`. With no environment variable set, the program
writes to `/output/entry.png` instead. It needs no network and no installed
packages, and every run produces exactly the same bytes.

## What it shows

- Lead story: Russian strikes kill 25 across Ukraine, German embassy in
  Kyiv damaged, Berlin summons the Russian ambassador.
- A tanker hits a sea mine and catches fire in the Strait of Hormuz.
- Nepal declares nearly 4,000 people missing since the August floods dead;
  the total toll reaches 5,366.
- Nvidia CEO Jensen Huang testifies before the US Senate on China chips.
- The US Senate unanimously backs releasing the Epstein files.
- Missile debris hits an office tower in Riyadh, injuring four.
- Ticker: Norway ousts the Nobel Peace Prize chair; Denmark and France
  sign a nuclear deterrence declaration.

Stories as reported on 3 December 2026 by Reuters, the Associated Press,
the BBC and Al Jazeera.

## How it works

`main.py` renders into its own framebuffer with a small 5x7 bitmap font and
encodes the PNG itself (zlib-compressed scanlines, CRC-checked chunks).
No image libraries are used.
