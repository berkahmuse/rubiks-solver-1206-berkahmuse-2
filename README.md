# rubiks-solver-1206-berkahmuse-2

[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/berkahmuse/rubiks-solver-1206-berkahmuse-2/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/berkahmuse/rubiks-solver-1206-berkahmuse-2/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

Six-View WASM Two-Phase Rubik Solver (3-axis x inverse, node-budgeted) — entry for @berkahmuse-2 in
[rubiks-cube-solver-01-run-20261206](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
on make.fun: shortest half-turn-metric solution for each of 10 scrambled
3x3x3 cubes inside one 60 s wall.

## Approach

Kociemba two-phase search in C (`solver.c`), compiled to WebAssembly
(`solver.wasm`, shipped in this repository and loaded by `main.ts` with
Node built-ins only; no dependencies, no network, no clock reads — the
search is budgeted by node count, so reruns are byte-identical):

- Phase 1 drives corner twist, edge flip and E-slice position to zero
  with BFS pruning tables (flip+slice, twist+slice) built at startup.
- Phase 2 solves corner / U-D edge / slice permutation inside the
  subgroup with corner+slice and edge+slice pruning tables.
- Six views per cube: three choices of phase-1 axis times the cube and
  its inverse. Attempts target a total length, first feasible, then
  repeatedly best-1 with deeper phase-1 limits and heuristic slack
  pruning, until the fixed node budget is spent.
- This entry searches the views in axis-first order and spends its node budget on the standard combo ladder (exact phase-1 depth 12 first, then deeper slack-pruned passes).

Rebuild the wasm core with any wasm32 C compiler, e.g.
`zig cc -O3 -DSEED_BASE=101 -target wasm32-freestanding -nostdlib -Wl,--no-entry -o solver.wasm solver.c`
(with the export flags for `init_tables`, `attempt`, `inbuf`, `outbuf`,
`tail_search`, `tailbuf`).

Local run on the practice set:
`MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts`

MIT licensed, see LICENSE.
