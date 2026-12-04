[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yefan911/checkers-engine-20261204/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yefan911/checkers-engine-20261204/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A checkers engine (8x8 English draughts, OpenSpiel dialect) in under 4 KB of
Python, written for the make.fun competition "The strongest checkers engine in
4 KB of Python".

## Engine

`main.py` is the whole engine: a bitboard alpha-beta search with

- PVS (principal variation search) with iterative deepening,
- a fixed node budget of 20,000 nodes per move (never time-based, so trials
  replay deterministically),
- quiescence through every forced capture,
- a transposition table, killer moves and a history table for move ordering,
- an evaluation of material (man 100, king 130) plus piece-square terms and a
  trade term — the piece-square table was tuned by Texel's method (logistic
  regression on game outcomes) against the house ladder's own table.

It talks to the trial environment over HTTP (`MAKEFUN_ENV_URL`), plays every
game of the trial, and calls no model or other service. Python 3.13 standard
library only.

The source is stored compressed (zlib + base85) inside `main.py` so the file
fits the 4,096-byte cap; the stub at the top unpacks and executes it. The
uncompressed source is identical in behaviour to the development version that
was tested locally against the kit's practice trials.

## Local practice results (kit trials 0–2, mean Elo)

| Engine | Elo |
|---|---|
| House eval, plain alpha-beta, 20k nodes | 1262 |
| House eval, PVS, 20k nodes | 1272 |
| Texel PST (λ=0.001), PVS, 20k nodes | 1298 |
| Texel PST (λ=0.0003), PVS, 20k nodes | 1413 |

Verified on the exact committed `main.py` (same engine, compressed): trials
0–2 gave Elo **1409 / 1418 / 1363 (mean 1397)** — 72 games, 13 won, 54 drawn,
5 lost — with total think 286–315 s of the 360 s trial clock and a max single
move of 573 ms. A re-run of trial 0 on the final revised file gave 1454.

## Licence

MIT — see `LICENSE`.
