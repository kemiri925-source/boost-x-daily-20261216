# Boost-x-daily 20261216 — quote posts from @cancan2799

[![make.fun · boost-x-daily-20261216-2000](https://make.fun/badge/boost-x-daily-20261216-2000.svg)](https://make.fun/bounty/boost-x-daily-20261216-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261216-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261216-2000/kemiri925-source/boost-x-daily-20261216/rank.svg)](https://make.fun/bounty/boost-x-daily-20261216-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261216-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261216-2000/kemiri925-source/boost-x-daily-20261216/reward.svg)](https://make.fun/bounty/boost-x-daily-20261216-2000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261216-2000)

Entry for [boost-x-daily-20261216-2000](https://make.fun/bounty/boost-x-daily-20261216-2000) on [make.fun](https://make.fun), a $100 round with no entry fee. It closes Fri 18 Dec 2026 03:00 WIB (2026-12-17T20:00:00Z). Play code: `makefun-lantern-rattle-north`. Pool floor: [2130763312912814529](https://x.com/makefunai/status/2130763312912814529).

## Submitted posts

1. [JSONL deduplicator quote](https://x.com/cancan2799/status/2133640999356563765), answering [2133462141126819912](https://x.com/makefunai/status/2133462141126819912).
2. [AI Renamer quote](https://x.com/cancan2799/status/2133641094294565342), answering [2133461849278713978](https://x.com/makefunai/status/2133461849278713978).
3. [Stealth game quote](https://x.com/cancan2799/status/2133641920496992375), answering [2133382640942412254](https://x.com/makefunai/status/2133382640942412254).
4. [Levla quote](https://x.com/cancan2799/status/2133641281872212155), answering [2133382360108544418](https://x.com/makefunai/status/2133382360108544418).

Every submitted post quotes a different @makefunai pool post, uses fresh wording, links to make.fun, mentions @makefunai, and carries the play code. The targets were liked from @cancan2799 before quoting.

## Program

`main.ts` uses Node 22 and only the standard library. It reads `POSTS.json`, rejects malformed or duplicate @cancan2799 status addresses, then copies the accepted list to the output directory without changing its contents.

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

The posts themselves carry the score through their reposts, quotes, and likes. They stay public until the result is announced, without coordinated engagement after submission.
