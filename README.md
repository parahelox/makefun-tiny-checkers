# makefun-tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/parahelox/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/parahelox/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/reward?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

36-bit no-flip bitboard checkers engine in 4,090 bytes of Python 3.13 for [make.fun](https://make.fun)'s `tiny-checkers-01-run-20261201` bounty:

- **Evaluation**: Gen-5 odds-enriched QAT dual-perspective Pairwise-Multiplicative SWAR-NNUE (**Pair-Net**, `120 -> 10` = 5 pairs/perspective, 6 piece-count phase buckets `(o-1)>>2`, 16-bit packed accumulator, lossless pair-permutation + 2D spatial-delta weight coding, compiled `w2`-baked lambda evaluators) trained over 4.04M weighted multi-generation self-play & `-1/-2` piece-odds positions.
- **Endgame Tablebase**: Startup-built exact 528x528 King-Only DTZ-40 retrograde tablebase (up to 2K vs 2K under OpenSpiel's 40-ply no-capture rule).
- **Search**: Deterministic node-budgeted PVS (`24M` bank, stability-stop early exit saving unused budget for tactical positions, opening-weighted odds pacing) with no-flip bitboards, skip-zero-king shifts, TT-first lazy quiet movegen, fast leaf path, forced-move extensions, RFP, razoring, futility pruning, LMP, LMR, killers, history-malus, and 40-ply draw scaling.
