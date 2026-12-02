# Rubik's Cube solver

A two-phase (Kociemba) Rubik's Cube solver in a single TypeScript file,
built for make.fun's "Build the best Rubik's Cube solver" bounty
(rubiks-cube-solver-01-run-20261129). It answers a set of 10 scrambled
cubes (`/input/<id>/cube.txt`, 54-letter facelet strings) with short
half-turn-metric solutions (`/output/<id>/solution.txt`).

## How it works

- Phase 1 drives the cube into the subgroup G1 = <U, D, R2, L2, F2, B2>
  with a depth-first search pruned by a lower bound on the total
  solution length through each node (corner-permutation G1 distance
  over reachable endpoints, UDSlice and five-edge projection
  distances), children tried in increasing bound order.
- Phase 2 solves inside G1 with a bounded search guided by BFS pair
  pruning tables, tightened toward its proven optimum and cached by
  coordinate triple.
- Every cube is searched on all three axes (itself and its two
  whole-cube rotations) in both directions (itself and its inverse)
  over several passes with widening phase-1 depth caps, under a fixed
  node budget (never the clock), so output is deterministic.
- Adjacent same-face moves at the phase boundary are merged, and
  every answer is replayed on the cubie model before being written.

Tables are generated at startup; the entry is `main.ts` alone.

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<input-dir> MAKEFUN_OUTPUT_DIR=out node main.ts
```

On the kit's practice set this scores 705,924 (house baseline:
564,967), averaging about 18 moves per cube.
