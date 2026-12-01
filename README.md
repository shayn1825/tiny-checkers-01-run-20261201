# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/shayn1825/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/shayn1825/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine I could fit in 4,096 bytes of Python: negamax with alpha-beta, a transposition table, capture-first move ordering, quiescence search over forced captures, and piece-square evaluation — all searched to a fixed node budget (never a clock), so every trial replays deterministically.

`main.py` is the whole engine: it plays the house gauntlet through the env at `MAKEFUN_ENV_URL` and nothing else. It is shipped as a zlib-compressed payload with a tiny unpacker (allowed by the rules; the payload and the unpacker together are under 4,096 bytes).

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8081 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1c6jcmp6&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
