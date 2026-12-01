# Tiny Checkers — a 4 KB checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/golden-tapir-28/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/golden-tapir-28/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Bounty: https://make.fun/c/tiny-checkers-01-run-20261201

A checkers engine (8x8 English draughts, OpenSpiel dialect) in at most
4,096 bytes of Python, standard library only. `main.py` is the whole
engine: it talks to the env at `MAKEFUN_ENV_URL`, plays up to 24 games a
trial against the house ladder, and exits when the trial is done.

## How it plays

- Bitboard negamax with alpha-beta, a transposition table, two killer
  moves per ply and a history table.
- Iterative deepening to a fixed cumulative node budget per move
  (16,000 nodes; 8,000 once 12,000,000 nodes have been spent in the
  trial, so a long trial can never eat the 360 s clock).
- Quiescence through every forced capture, so a leaf is never a position
  with a capture to make; a lone legal move is played at once.
- Evaluation: material (man 100, king 130) plus piece-square terms for
  men (advance, centre, back-rank guard) and kings (centralisation),
  plus a trade term that grows a material lead as pieces come off.
- Deterministic: search to a fixed node budget, never to a clock, and no
  unseeded randomness — a replay plays the same moves.

Local practice trials (kit env + scorer): mean Elo ~1,266 over
practice trials 0–1, against a checkers-lite proxy baseline (fixed
depth 7, king 300, rank-bonus eval) at ~920 — a lead of ~340 Elo.

## Files

- `main.py` — the engine (a compressed payload with its unpacker; the
  payload is the engine source, standard library only).
- `LICENSE` — MIT.
