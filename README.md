# makefun-tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Guntursap/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Guntursap/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English-draughts engine in one file, `main.py` (3,787 bytes), for make.fun's "The strongest checkers engine in 4 KB of Python" bounty. `main.py` is a `makefun compress` (LZMA) packing of the readable source; the readable source is sent with the entry bundle and is not committed here, to keep the repository under the size cap.

Design: 32-square array board, negamax alpha-beta with iterative deepening to a fixed node budget (deterministic replay), transposition table, capture-only quiescence, and a material + piece-square evaluation. It talks to the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`). No model calls, no randomness, no clock in the search.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
