# 0x88 Alpha-Beta Checkers Engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dexalot4-wq/tiny-checkers-01/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dexalot4-wq/tiny-checkers-01/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the
[make.fun](https://make.fun/c/tiny-checkers-01-run-20261201) bounty
"The strongest checkers engine in 4 KB of Python, 1 December 2026".

`main.py` is the whole engine: a 0x88-board alpha-beta search with iterative
deepening to a fixed node budget (never a clock, so replays are identical),
transposition table, killer + history move ordering, late-move reductions,
and quiescence through every forced capture. Evaluation is material
(man 100, king 130) plus piece-square terms and an endgame trade term.

It plays the house ladder through the env at `MAKEFUN_ENV_URL`, makes no
model call, and reads no other file. Python 3.13, standard library only.

## Local practice (dev kit)

```sh
node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process
```

Practice trial-0 (local, kit env): Elo 1267, 6 won / 11 drawn / 7 lost,
207 of 360 seconds of clock used. Practice Elo, not a promise: the final
is decided on the scored instances.
