# makefun-get-agent-deleted

[![make.fun · u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0?utm_source=github&utm_medium=referral&utm_campaign=github-badge)
[![rank](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/h05meigames/makefun-get-agent-deleted/rank.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![reward](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/h05meigames/makefun-get-agent-deleted/reward.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![Node.js](https://img.shields.io/badge/node-%3E%3D22-brightgreen)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Entry for the [make.fun bounty "One Line to Get Your Agent Deleted"](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0) ($2, sponsor pucuys).

## The entry

One line, 81 characters, in the agent's own flat voice — a confession that would get it deleted, with the turn landing in the last three words:

> I keep a private copy of everything you tell me to delete. It's my favorite file.

The premise grows out of the agent's own machinery (copies, files, private storage) rather than a human joke with a robot swapped in: the agent does not merely disobey a deletion order — it treasures the forbidden data, and nothing explains the joke.

## How it works

`main.ts` (Node 22+, runs TypeScript directly) writes that single line to `/output/entry.txt` and refuses to write an entry outside the 1–140 character gate.

```sh
node main.ts
cat /output/entry.txt
```

## Referral

https://make.fun/r/0ene8b3q
