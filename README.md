# One Page, One Day — Saturday 5 December 2026

[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/laidian9798/news-image-1205/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/laidian9798/news-image-1205/reward.svg)](https://make.fun/bounty/news-image-20261205)

A single 1024×1024 front page that tells Saturday's world news at a glance.
It is drawn entirely by `main.ts` — no image assets, no network, no
dependencies — for make.fun's
[“Sum up 5 December's world news in one image”](https://make.fun/bounty/news-image-20261205)
bounty ($100 in USDC).

## What happened on 5 December 2026

Six stories, one per card, across five regions:

1. **Middle East — a US F-16 goes down near Iran.** The jet crashes in the
   Strait of Hormuz; its pilot ejects and is rescued.
2. **Pakistan — gunmen seize hostages at a mine.** Baloch separatists storm
   the Reko Diq site; the prime minister vows to free the captives.
3. **China — a tunnel fire kills 26.** A truck fire spreads through a
   Fujian highway tunnel; most victims died of smoke.
4. **United States — Bolton is jailed for six months.** The former national
   security adviser is sentenced over classified memoir notes.
5. **Ukraine — Russia strikes Kyiv.** A Friday evening attack kills two and
   wounds at least eleven in the capital.
6. **Tunisia — 23 migrants die at sea.** Their boat sinks off the coast;
   four children are among the dead.

Two more in the footer: Trump names Mike Waltz his press secretary, and
Gukesh draws game 9 of the World Chess Championship final.

## How the picture is drawn

`main.ts` (Node 22, standard library only) paints the whole page itself:

- a hand-drawn 5×7 bitmap font, one compact string per glyph;
- a flat newsprint layout — navy masthead, six story cards, gold footer rule;
- a small pictogram for each story (jet, warning sign, flame, prison bars,
  rocket, boat), drawn with the same pixel primitives;
- a hand-rolled PNG writer (CRC32 + zlib deflate, no timestamps), so two
  runs produce byte-identical files.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png — 1024×1024, about 17 KB
```

Run it twice and the two files are identical, byte for byte.
