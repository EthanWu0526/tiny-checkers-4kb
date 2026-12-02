# tiny-checkers-01

A checkers engine in 4 KB of Python, written for the make.fun bounty
"The strongest checkers engine in 4 KB of Python, 1 December 2026".

`main.py` is the whole engine (3,786 bytes): bitboard move generation
(compulsory capture, multi-jump, crowning ends the move), negamax
alpha-beta with a transposition table, killer/history move ordering,
capture quiescence, and iterative deepening on a fixed node budget —
never a clock, so replays play the same moves. Evaluation is material
(man 100, king 150) plus piece-square tables and a trade bonus. It
speaks the make.fun env protocol (`MAKEFUN_ENV_URL`) and plays a full
trial as either colour. Python 3.13 standard library only.

`engine_src.py` is the readable source `main.py` was compressed from
(with the kit's `compress` command); it is not part of the entry.

## Run it

```
MAKEFUN_ENV_URL=<game-server-url> python3 main.py
```

Practice trials (kit `grade-local` equivalent, run locally against the
dev kit's env server, king value 150, 5,000 nodes/move): mean Elo 1102
over practice trials 0–2 (1006 / 1154 / 1147); the house baseline
(checkers-lite at fixed depth 7) scores 713 on the same trial.
