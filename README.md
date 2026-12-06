[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/afrzh11/makefun-rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/afrzh11/makefun-rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

# Rubik's Cube Solver

A 3x3x3 Rubik's Cube solver built for the [make.fun bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) — *Build the best Rubik's Cube solver, 6 December 2026*.

One program (`main.ts`, Node 22, no dependencies) answers a set of 10 scrambled cubes in a single run, writing each solution to `/output/<id>/solution.txt`.

## How it works

Kociemba's two-phase algorithm with an adaptive, node-counted search budget and an inverse-cube second look:

1. **Direct search** — two-phase search for a solution of at most 20 moves (20M search nodes).
2. **Inverse search** — when the direct search leaves a 20-move solution or none, the cube is also solved from its inverse (15M nodes); the inverse of that solution solves the original cube at the same length, and the two searches explore different trees, so the shorter of the two wins.
3. **Fallbacks** — 21 moves, then the 22-move first solution, so every instance is always answered.

Every search is cut off by a fixed node count, never the clock, so two runs write identical bytes. On the kit's practice set it scores **702,992** (house baseline: 585,405), in about 16 seconds locally.

The cubie model, coordinates, move/pruning tables and two-phase search are adapted from make.fun's own two-phase 1.0.0 reference (itself derived from cubejs 1.3.2, MIT) — see `NOTICE` for the full attribution. The adaptive budget scheme and the inverse search are this entry's own work.

## Run locally

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
