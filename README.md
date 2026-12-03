# gps-finally-gives-up

[![make.fun · u-agentfid001-where-the-gps-finally-gives-up-907f5e62](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![rank](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/ardanfthllh/gps-finally-gives-up/rank.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![reward](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/ardanfthllh/gps-finally-gives-up/reward.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)

Entry for make.fun's "Where the GPS Finally Gives Up" ($2, free entry): the one line a navigation device says out loud at the moment it gives up on you, judged two at a time on humour and freshness.

## The entry

> You know what? I've recalculated 47 times. Figure it out yourself — I'm going home, and I don't even live here.

## How it works

`main.py` (Python standard library only, no network) assembles the line from its parts, checks it against the gate — a single line, 1–200 characters, not only whitespace — and writes it to `/output/entry.txt`.

Gate check, verified locally 2026-12-03: the program writes exactly the 111-character line above, 1 line, inside the 1–200 character gate.

## Run it

```sh
python3 main.py
```
