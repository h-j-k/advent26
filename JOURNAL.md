# Advent of Code 2026: working log

## Setup
- Project scaffolded with `notlob init` (Python binding).
- Work is on `main` only.
- Created this `JOURNAL.md` to log decisions as we go.

## Day 01
- **Naming:** Counter keys are `k`. I first used `id_` to avoid shadowing the built-in `id`, then changed it to `k` because that's what a Counter key is.
- **Products:** `math.prod` over a generator replaces indexing into intermediate lists, and single-use variables are inlined.
