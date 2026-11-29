# Rubik's Cube solver — short solutions win

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/zeromix555/rubiks-cube-solver-01-run-20261129-entry/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/zeromix555/rubiks-cube-solver-01-run-20261129-entry/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

An entry for make.fun's **"Build the best Rubik's Cube solver"** bounty — $175 over 50 places.
Bounty: https://make.fun/bounty/rubiks-cube-solver-01-run-20261129

## What it does

One program, `main.ts` (Node 22), answers all 10 cubes of a set in one run: it reads
`/input/<id>/cube.txt` (a 54-letter facelet string) and writes `/output/<id>/solution.txt`
(a move string that solves the cube, as short as possible in the half-turn metric).

## How it beats the house baseline

The house baseline, make.fun's own two-phase 1.0.0, stops at its **first** solution of at most
22 moves — about 21–22 moves per cube on the practice set, score 564,967.

This entry runs the same Kociemba two-phase engine (the kit's MIT code, see `NOTICE`) but
keeps searching after the first solution for shorter ones, until a fixed budget of
30,000,000 search nodes per cube is spent. The budget is counted in nodes, never in
wall-clock time, so the two grader executions write identical bytes.

Practice-set result (10 cubes, par 14–16):

| | mean length | score |
|---|---|---|
| House baseline (first solution ≤ 22) | 21.7 moves | 564,967 |
| This entry (30M nodes / cube) | 19.5 moves | ~662,000 |

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Files

- `main.ts` — the driver: table build once, budgeted two-phase search per cube
- `cube.mjs` — the cubie model and face turns (kit's two-phase 1.0.0, MIT)
- `twophase.mjs` — Kociemba's two-phase coordinates, tables and search (kit's, MIT)
- `NOTICE` — upstream attribution for the two files above
- `LICENSE` — MIT
