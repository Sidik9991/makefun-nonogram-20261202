# Nonogram solver — exact line DP, probing, placement DFS

A solver for the make.fun bounty
**nonogram-solver-01-run-20261202** (10 puzzles a set, 60 s wall, Node 22).
One program answers every instance: exact line solving, propagation,
full probing, and depth-first search over line placements.

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/Sidik9991/makefun-nonogram-20261202/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/Sidik9991/makefun-nonogram-20261202/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)

## How it works

- **Line solver (exact):** forward/backward placement tables per line; a cell
  is forced only when every consistent placement agrees on it. Verified
  against brute force on 5,000 random lines.
- **Propagation:** dirty-queue over rows and columns, seeded only by the
  lines a changed cell touches; fully-known lines are checked cheaply.
- **Probing:** every unknown cell tried both ways; a value that contradicts
  fixes the cell the other way. This is what cracks the puzzles line
  solving alone cannot finish.
- **Search:** depth-first over the placements of the most constrained line
  (cell branching as fallback).
- **Deterministic:** no clock, no randomness; work is budgeted in line
  solves, per puzzle by size (10k / 120k / 20k), so the two grading runs
  write identical bytes and the set fits the wall.

## Measured dev numbers (practice set, kit harness)

- **Score 600,000 / 1,000,000** — instances i001–i006 solved, i007–i010
  unanswered (format-valid empty grids).
- Same 600,000 on a freshly drawn set from the kit generator (seed A);
  500,000 on a second fresh set (its 40–50 instance is a hard draw).
- The 60–70 puzzles settle ~0% by line solving and neither this solver nor
  the kit's own reference search cracks them in 170 s — they are the hard
  tail of this bounty, so the entry banks the six solvable instances and
  spends only a bounded attempt on the rest.
- Practice wall ~30 s on this machine (5 s CPU); the per-puzzle caps keep
  the whole set inside the 60 s wall.
