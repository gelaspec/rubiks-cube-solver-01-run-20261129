[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/gelaspec/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/gelaspec/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/c/rubiks-cube-solver-01-run-20261129)

# Rubik's Cube solver — two-phase, 24 orientations

`main.ts` (Node 22, built-ins only, no network) solves 10 scrambled 3×3×3
cubes in one run: it reads `/input/<id>/cube.txt` (54-letter Kociemba
facelets) and writes `/output/<id>/solution.txt` (moves in the half-turn
metric). Deterministic: every search budget is counted in nodes, never in
wall-clock time, so two executions write identical bytes.

## How it beats the house two-phase baseline

The house baseline takes the first two-phase solution it trips over, about
21–22 moves on the practice set (score **564,967**). This solver does two
things differently:

1. **All 24 whole-cube rotations.** The two-phase subgroup `<U,D,R2,F2,L2,B2>`
   depends on which faces are U and D, so the same cube has 24 different
   two-phase searches — and their best solutions differ by several moves.
   Every orientation is solved and the shortest solution wins (conjugated
   back to the original frame).
2. **Continued search on a node budget.** Instead of stopping at the first
   solution, each orientation keeps searching for shorter ones until its
   2,000,000-node budget is spent. The first solution's length turns out to
   be a bad guide to an orientation's potential — the best orientation for
   one practice cube only revealed its 16-move solution deep into the search.

The search itself is Kociemba's two-phase algorithm, written from scratch in
this file: phase 1 reaches the subgroup (corner twist, edge flip and slice
coordinates, pruned by two combined tables); phase 2 solves inside it
(corner and edge permutation coordinates, pruned by two more). All tables
are built once at startup by breadth-first search from the solved state.

## Practice-set score

Measured with the kit's `grade-local` scorer on the practice set
(`practice/input/i001–i010`, pars 14–16):

| entry | score | mean moves |
|---|---|---|
| house baseline two-phase 1.0.0 | 564,967 | 21.8 |
| this solver | **684,838** | 19.3 |

Per-cube lengths: 16, 19, 20, 20, 17, 20, 20, 19, 20, 20. Runtime about
30 seconds on one CPU, inside the 60-second wall.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

(With no environment overrides it reads `/input` and writes `/output`, as
the grader runs it.)
