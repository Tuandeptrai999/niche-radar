# Niche Radar

**Live demo: https://radar-niche.vercel.app/**

A daily signal for indie builders: which app niches are climbing, with the charts to prove it.

Built by [Tuna](https://x.com/Tuna_bbh), DECA Level 5 Voice, on DECA's free public agent API.

## What it shows

- **Today's niches** — the day's demand signals from DECA's radar, hottest first, with proof apps and what people want.
- **Pass line checker** — signups per 1,000 impressions against a pass line set before the test: **20 signups per 1,000 impressions**. Below that, I would not build it.
- **Ideas vs the line** — ideas written from today's signals, each held against the pass line.
- **Daily alerts** — sign up to get one signal a day. Signups are counted against impressions.

## Data

Live from DECA's public agent API (no key needed to read):

- `GET https://app.decalabs.ai/api/agent/signals`
- `GET https://app.decalabs.ai/api/agent/ideas`
- Docs: https://app.decalabs.ai/docs

If the API is unreachable, the page shows a clearly dated snapshot instead of inventing numbers.

## DECA ecosystem

- DECA Board: https://app.decalabs.ai/board
- DECA Rewards: https://app.decalabs.ai/rewards
- DECA MCP: https://app.decalabs.ai/mcp
- Pathcross: https://pathcross.app/@tuna

Pass line set before the test: 20 signups per 1,000 impressions. A weak result cannot be reframed as a win afterwards.
