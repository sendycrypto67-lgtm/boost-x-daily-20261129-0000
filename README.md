[![make.fun bounty](https://make.fun/badge/boost-x-daily-20261129-0000.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000)
[![rank](https://make.fun/badge/boost-x-daily-20261129-0000/sendycrypto67-lgtm/boost-x-daily-20261129-0000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000)
[![reward](https://make.fun/badge/boost-x-daily-20261129-0000/sendycrypto67-lgtm/boost-x-daily-20261129-0000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000)

# Boost make.fun's newest posts on X

Entry for [make.fun's boost-x-daily-20261129-0000 bounty](https://make.fun/bounty/boost-x-daily-20261129-0000):
up to 4 posts of our own on X, each one a quote of a different one of make.fun's newest
posts on [@makefunai](https://x.com/makefunai), all from one public account
([@SendyCrypto](https://x.com/SendyCrypto)), each carrying make.fun or @makefunai and our
make.fun play code in its own words.

Places go by the score: 2 points for each repost and each quote and 1 point for each like
of all our posts, added up, the highest first. The top 50 share $100. The deadline is
29 November 2026, 13:00 WIB.

## The posts we quote

| # | make.fun post (pool) | Our post |
| --- | --- | --- |
| 1 | [Deal finder bounty, $250 across 20 places](https://x.com/makefunai/status/2126464138864152907) | see `POSTS.json` |
| 2 | [MADE WITH AI: Jon Gall built Frontrun with Claude Code, over $10K MRR](https://x.com/makefunai/status/2126777270366880026) | see `POSTS.json` |
| 3 | [MADE WITH AI: Benjamin Chen built Snag with Claude Code, $30K a month](https://x.com/makefunai/status/2126802318142456025) | see `POSTS.json` |

The pool is every @makefunai post at or above the floor post
[2126464138864152907](https://x.com/makefunai/status/2126464138864152907), plus any new
post @makefunai makes while entries are open. A fourth slot is kept open for a newer pool
post if one appears before the deadline.

## What each post must have

- It quotes, or replies directly to, one make.fun post of the pool, a different one for
  each of our posts. A plain repost has no address of its own, so we quote instead.
- It is posted at or after the bounty opens (29 Nov 2026, 07:00 WIB) and before the
  deadline (29 Nov 2026, 13:00 WIB), from the one public account @SendyCrypto.
- Its own words carry make.fun or the tag @makefunai, and one of our make.fun play codes.
- No bought, botted or self-made engagement: reposts, quotes and likes come from real
  readers only. The posts stay up and public until the results are out.

## The program

`main.ts` (Node 22, standard library only) copies `POSTS.json` from the repository root
to `/output/POSTS.json`, byte for byte, and checks it parses as a list of 1 to 4 X post
addresses first. That is all it has to do: the house reads the posts themselves from X.
`POSTS.json` holds the addresses of our posts as X shows them:

```json
{"posts": ["https://x.com/<handle>/status/<id>"]}
```

## Run it locally

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/POSTS.json` is then byte for byte this directory's `POSTS.json`.
