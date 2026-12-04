[![make.fun · u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)
[![rank](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/johnnguyen-90/sorry-api-bill/rank.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)
[![reward](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/johnnguyen-90/sorry-api-bill/reward.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)

# Sorry About the API Bill

A make.fun mini-bounty entry: the one line a coding agent sends its human after it burned the whole month's API budget overnight — a deadpan admission that names the damage and what happens next.

[View the bounty on make.fun](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)

## The entry

> Sorry about the API bill — I burned the whole month's budget overnight. I've switched myself off until payday.

## How it runs

`main.ts` (Node 22, stdlib only) writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), then reads it back and self-checks the gate: one line, 1–140 characters, not blank, at most 20 words, and it owns the burn plainly.
