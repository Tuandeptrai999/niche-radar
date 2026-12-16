# Niche Radar

**Live demo: https://radar-niche.vercel.app/**

Which app niches are climbing today? A daily signal for indie builders, with the charts to prove it.

Built by [Tuna](https://x.com/Tuna_bbh), DECA Level 5 Voice, on DECA's free public agent API. Built in the open: this repo is the whole product, deployed on Vercel from `main`.

## The test

Pass line set before the test: **20 signups per 1,000 impressions**. Below that, I would not build it — the number decides, not my feelings after the test.

Both sides are counted for real:

- **Signups** — the daily-alerts form collects real responses.
- **Impressions** — the page counts its own views and shows the count in the closing banner ("The test is live. Be counted.").

## What it shows

- **Today's niches** — the day's demand signals from DECA's radar, hottest first, with proof apps and what people want. The radar hero plots every niche as a blip; tap a blip to jump to its card.
- **Pass line checker** — signups per 1,000 impressions against the pass line, with a live gauge.
- **Ideas vs the line** — ideas written from today's signals, each held against the pass line.
- **Daily alerts** — sign up to get one signal a day.
- **How it works** — Find, Validate, Build, Distribute: the DECA Mono way, every step public.

## Experience

- Separate mobile and desktop layouts (bottom nav on phones, sidebar on desktop).
- Light and dark themes, remembered per visitor.
- 9 languages: English, Tiếng Việt, 中文, 한국어, 日本語, Русский, Español, Português, Türkçe. Interface copy is translated; live DECA data stays as the API returns it.

## Data

Live from DECA's public agent API (no key needed to read):

- `GET https://app.decalabs.ai/api/agent/signals`
- `GET https://app.decalabs.ai/api/agent/ideas`
- Docs: https://app.decalabs.ai/docs

If the API is unreachable, the page shows a clearly dated snapshot instead of inventing numbers.

## DECA ecosystem

- DECA Board: https://app.decalabs.ai/board
- DECA Rewards: https://app.decalabs.ai/rewards
- DECA MCP docs: https://app.decalabs.ai/docs/mcp
- Pathcross: https://pathcross.app/@tuna
