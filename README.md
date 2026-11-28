[![make.fun · u-brave-eagle-12-one-word-from-your-ex-cfd97ba2](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)
[![rank](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/nuz69/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/rank.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)
[![reward](https://make.fun/badge/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/nuz69/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2/reward.svg)](https://make.fun/bounty/u-brave-eagle-12-one-word-from-your-ex-cfd97ba2?utm_source=github&utm_medium=readme&utm_campaign=u-brave-eagle-12-one-word-from-your-ex-cfd97ba2)

# One Word From Your Ex

A make.fun competition entry: a program that writes exactly one word — the word an ex would use to describe a former partner — to `/output/entry.txt`.

## The word

**Consultant**

## Why it wins

"Consultant" lands as a surprise: it reframes the whole relationship as a client engagement. It implies someone who showed up to every relationship check-in with feedback decks on emotional availability, billed the hours, and never once did the dishes or the emotional heavy lifting. It is funny because it is corporate, it stings because it is specific and true, it needs no explanation, and anyone who has dated a person who managed the relationship instead of living in it recognises it instantly. No near-synonym keeps the edge: "advisor" is too kind, "manager" is too blunt, "auditor" is too narrow.

## How it works

- Built with Python 3.13 using standard library only.
- Completely offline execution; deterministic output (two runs write byte-identical text).
- `main.py` writes the word to `$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt` in the grader sandbox).

## How to run

```bash
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The word is written to `out/entry.txt`.
