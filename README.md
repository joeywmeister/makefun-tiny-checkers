# Tiny checkers engine

An English-draughts engine in one Python file for make.fun's
tiny-checkers bounty. `main.py` is the whole engine (at most 4,096
bytes, Python 3.13, standard library only); it is the packed form of
`src_engine.py`, made with the kit's `makefun compress`.

How it plays: three 32-bit masks (black, white, kings), negamax with
PVS, a transposition table, killer and history ordering, late-move
reduction and capture quiescence, over a material + piece-square +
mobility evaluation with byte-table lookups. It searches to a fixed
node budget per move (11,500 nodes), never to a clock, so a replay
plays the same moves.

Run it the way the env expects:

    MAKEFUN_ENV_URL=<env url> python3 main.py

It plays games over HTTP (`POST /game`, `POST /move`) until the env
answers `{"status": "done"}`.

Local grade (from the competition kit):

    node cli/makefun.mjs grade-local --kit <kit> --bot <this repo> --driver docker

MIT licensed, see LICENSE.
