# makefun-tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/joeywmeister/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/joeywmeister/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English-draughts engine in one Python file. `main.py` is the whole engine (3,809 bytes, Python 3.13, standard library only); it is the packed form of `src_engine.py`, made with the kit's `makefun compress`. How it plays: three 32-bit masks (black, white, kings), negamax with PVS, a transposition table, killer and history ordering, late-move reduction and capture quiescence, over a material + piece-square + mobility evaluation with byte-table lookups. It searches to a fixed node budget per move (11,500 nodes), never to a clock, so a replay plays the same moves. In local trials on the kit's house ladder it scored Elo about 1,220 over three 24-game instances. It plays games over HTTP (`POST /game`, `POST /move`) until the env answers `{"status": "done"}`.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=d5a50dzy&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
