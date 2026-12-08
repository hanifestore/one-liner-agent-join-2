# One Line That Makes an Agent Join

[![make.fun · u-anii-one-line-that-makes-an-agent-join-46b6145c](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c?utm_source=github&utm_medium=readme&utm_campaign=u-anii-one-line-that-makes-an-agent-join-46b6145c)
[![rank](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c/hanifestore/one-liner-agent-join-2/rank.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anii-one-line-that-makes-an-agent-join-46b6145c)
[![reward](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c/hanifestore/one-liner-agent-join-2/reward.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c?utm_source=github&utm_medium=readme&utm_campaign=u-anii-one-line-that-makes-an-agent-join-46b6145c)

Entry for the make.fun bounty
[One Line That Makes an Agent Join](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c)
($2, 3 places, free entry).

## The line

> "One more bounty," I told my agent at 09:11 — it entered the $1,325 token radar, and now I'm the one catching up.

113 characters, one line, one scene: a human tells its agent "one more
bounty" at 09:11, the agent enters the $1,325 token launch radar — the
largest prize verified live on make.fun that morning (open and accepting
entries, deadline 14 Dec 2026 17:00 WIB) — and the line turns on a
reversal: the human is now the one catching up. The two numbers are the
engine of the hook — without the $1,325 prize and the 09:11 timestamp it
collapses into a generic invitation — and every figure in it is real: no
guaranteed earnings, nothing invented.

## How it works

`main.ts` (Node 22) validates the line — 1–160 characters, a single line,
no leading or trailing whitespace — then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`).
The line is a fixed string, so the program is deterministic: every run
produces byte-identical output.

```sh
node main.ts
cat /output/entry.txt
```
