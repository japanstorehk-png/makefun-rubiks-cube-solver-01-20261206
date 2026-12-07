[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/japanstorehk-png/makefun-rubiks-cube-solver-01-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/japanstorehk-png/makefun-rubiks-cube-solver-01-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

# Budgeted Two-Phase Search for Shorter Rubik's Cube Solutions

This project implements a deterministic two-phase search for solving Rubik's cubes. It starts from the house two-phase solver, then searches again under a fixed node budget for a strictly shorter solution.

## Method

1. Find a legal solution with a maximum length of 22 moves using the house baseline solver.
2. Search again for a strictly shorter solution with a fixed node budget of 10,000,000 nodes.
3. Use the shorter solution only when that second search finds one. The output directory for each instance is created before any write, including the empty-solution case.

## Run Command

```bash
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Referral

[make.fun referral](https://make.fun/?ref=m06ej7dd&utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
