# Rubik's Cube solver — make.fun rubiks-cube-solver-01-run-20261206

A two-phase (Kociemba-style) solver in a single `main.ts` (Node 22, no installs, no
network). It reads `/input/i001..i010/cube.txt` and writes `/output/<id>/solution.txt`
for every cube.

## Approach

- **Base algorithm:** Herbert Kociemba's two-phase algorithm as cubejs 1.3.2 implements
  it — the same code the kit's house baseline (`baselines/two-phase/`, MIT, see
  `NOTICE`) is built from. Phase 1 reaches the subgroup `<U, D, R2, F2, L2, B2>`
  (edges and corners oriented, E-slice edges in the E-slice); phase 2 solves inside it.
- **Our addition 1 — a third phase-1 pruning table.** Besides the kit's
  (slice, twist) and (slice, flip) tables, we build a (twist, flip) combined table
  (2,187 × 2,048 = 4,478,976 entries, built at run time) and prune phase 1 with
  `max(sliceTwist, sliceFlip, twistFlip)`. On the practice set this cuts the phase-1
  tree ~3.5× (e.g. the depth-12 tree falls from ~23.6M to ~7.0M nodes).
- **Our addition 2 — one single-pass, node-budgeted improvement search.** The search
  finds its first solution of at most 22 moves early (small phase-1 depth) and then
  keeps searching for shorter ones until a fixed budget of 12,000,000 search nodes
  per cube is spent — all in one traversal, with no second pass re-exploring the same
  tree. The budget counts nodes, never wall-clock time, so the two grading executions
  produce byte-identical output. Every solution is verified by replaying it on the
  cube before it is written; a wider first-solution pass (40M nodes) is kept as a
  safety net for the practically unreachable case where the budget is spent before
  any solution is found.
- **Faster table builds.** All four pruning tables are built with a queue BFS
  (each state expanded once) instead of the kit's scan-per-depth BFS, and a
  precomputed slice move table removes a division from the hot loop.

## Measured results (local, `--driver process`)

| Set | This entry | House baseline (two-phase 1.0.0) | Margin |
| --- | --- | --- | --- |
| Practice set (kit) | **667,388** | 585,405 | **+81,983** |
| Fresh set, new seed (generator) | **691,329** | 600,946 | **+90,383** |

Practice solutions: 20, 20, 20, 20, 19, 20, 21, 18, 19, 20 moves (par 14–16).
Fresh-set solutions: 18, 19, 21, 19, 20, 19, 19, 20, 20, 21 moves (par 14–16).
All 10 instances answered on both sets (`passed: 1`).

Runtime for the full 10-cube set: ~9–10 s locally (table build ~2 s, search ~0.7 s
per cube), against the 60 s wall. Two runs on the practice set write byte-identical
outputs (determinism check passed).

## Files

- `main.ts` — the whole solver (cube model, coordinates, tables, search, driver).
- `LICENSE` — MIT (this entry's licence).
- `NOTICE` — attribution for the cubejs-derived base code (MIT, unchanged from the kit).

## Notes / risks

- The search is node-budgeted, not optimal: on the practice set it finds 18–21
  move solutions where the scramble length is 16–18, so the theoretical ceiling
  (optimal solutions, ~800k+) is not reached. A 30M-node probe only reached
  672,250, because the phase-1 tree grows ~13× per depth (depth 13 alone costs
  ~85M nodes); more nodes buy almost nothing, so the budget is set for time safety
  instead.
- The grading sandbox is slower than this machine (the PNG entry timed out there
  at 31 s local). At ~9–10 s local this entry has roughly 6× headroom against the
  60 s wall.
- No clock, environment, or network reads anywhere in the search path, so the
  output cannot vary between the two grading executions.
