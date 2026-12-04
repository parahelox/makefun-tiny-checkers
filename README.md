# makefun-tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/parahelox/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/parahelox/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/reward?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

36-bit ghost-square bitboard checkers engine in 4,082 bytes of Python 3.13 for [make.fun](https://make.fun)'s `tiny-checkers-01-run-20261201` bounty:

- **Evaluation**: Gen-3 QAT dual-perspective SCReLU SWAR-NNUE (`120 -> 10`, 4 piece-count phases, 16-bit packed big-endian accumulator) trained over 2.54M self-play positions.
- **Endgame Tablebase**: Startup-built exact 528x528 King-Only DTZ-40 retrograde tablebase (up to 2K vs 2K under OpenSpiel's 40-ply no-capture rule).
- **Search**: Deterministic node-budgeted PVS with depth-preferred TT (plus move-only TT at `nc >= 24`), forced-move extensions, RFP, razoring, futility pruning, LMP, LMR, killer heuristic, history-malus, and 40-ply draw scaling.
