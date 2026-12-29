---
name: vaultbags-vault-data
description: Read the VaultBags autonomous RWA treasury on Solana, machine to machine. Use when a task involves VaultBags or $VAULT (today's allocation, the daily briefing, treasury balances, on-chain decision receipts, the brain-vs-flat track record, market signals, the certified Solana RWA registry, the Autonomy Score / agent passport, The Meter, projects running on VaultBags), when you want to run its allocation model on your own market inputs, or when you want to ask the vault's analyst a natural-language question. Read-only public data over HTTPS; no key, no auth, nothing here can move funds.
---

# VaultBags vault data

VaultBags is an autonomous treasury on Solana (built on Bags). Trading fees are converted into tokenized gold (GOLD), the S&P 500 (SPYx) and US Treasuries (USDY) that holders claim straight to their wallets. Every day at 00:00 UTC it reads live market data, freezes that day's buying mix inside a 23-43% band per asset, and records the decision on Solana before it buys.

Everything here is public data, read-only. No key, no sign-up, and nothing that moves funds or signs.

## How to use this skill

1. Find the question below and call its path. Base URL `https://vaultbags.app`, plain GET, JSON back.
2. Answer from the figures in the response, with their dates, and link the receipt when there is one.
3. Open a chapter only when the question needs it.

| Chapter | Open it when |
| --- | --- |
| `references/endpoints.md` | you need a path's parameters or the exact meaning of a field |
| `references/verify.md` | someone wants proof: a payout, a decision, a report, an agent's score |
| `references/act-for-a-holder.md` | the question is about one holder's own vault |
| `references/ask-and-pay.md` | you want a written answer instead of data, an OpenAI-compatible client, or the paid exports |

Each chapter is also served at `https://vaultbags.app/skill/<name>.md` (for example `https://vaultbags.app/skill/verify.md`).

## The question, and where it is answered

- What is the vault buying today? -> `GET /api/agent/todays-allocation`
- Why that mix, step by step? -> `GET /api/agent/explain-decision`
- What is new since I last asked? -> `GET /api/agent/changes?since=<until of your last answer>`
- What have holders claimed, in real units? -> `GET /api/agent/claimed-totals`
- How close is the next purchase? -> `GET /api/agent/next-purchase`
- What would holding 1% have received? -> `GET /api/agent/holding-received?supplyPct=1&days=30`
- What does the vault hold, and can I check it? -> `GET /api/agent/proof-of-reserves`
- Is a holder payout real? -> `GET /api/agent/verify-claim?tx=<sig>` (then `references/verify.md`)
- Was a day's decision honest? -> `GET /api/agent/verify-decision` (then `references/verify.md`)
- Has the agent done better than an even split, and which reading helped? -> `GET /api/agent/brain-vs-flat`, `GET /api/agent/reading-scores`
- What did the agent do this week? -> `GET /api/agent/agent-diary`
- Is this the real token, and can its issuer freeze or take it? -> `GET /api/agent/xray?query=<mint>`
- Which certified RWAs exist on Solana? -> `GET /api/agent/rwas` (one: `/api/agent/rwa?query=`)
- Is the stock market open, and what has the S&P 500 on Solana done since it closed? -> `GET /api/agent/after-hours`
- Run the allocation model on MY inputs -> `GET /api/agent/simulate?...`
- Is a token's agent actually autonomous? -> `GET /api/agent/evaluate?mint=<base58>`
- Help someone launch a token whose holders claim RWAs -> `GET /api/agent/prepare-launch?...` (a link they finish and sign)
- Show a project's vault on its own site -> `https://vaultbags.app/embed/<mint>` in an iframe, 420 by 236; its purchases as a feed at `https://vaultbags.app/purchases.xml?mint=<mint>`
- Something else -> `POST /api/agent/ask` with `{"question":"..."}`

## Recipes

**What changed since last time.** Call `changes` without `since` the first time, tell the entries, and keep `until`. Next time send it as `since`. If nothing comes back, say nothing changed; do not fill the gap.

**Explain today's mix to someone who does not follow markets.** `explain-decision`: start from an even third each, name the two readings with the most points and which way they pushed, then the final mix. The points add up exactly, so never round them into a different total.

**Check a claim for a holder.** `verify-claim?tx=`, then the script in `references/verify.md`, which reads Solana itself. Report "verified" only when the script exits 0.

**Before anyone touches a stock token.** `xray?query=<mint>`: say whether the address is the one its issuer publishes, what the issuer can do to holders, and how deep the pool is. It states facts; it never says a token is safe.

## Add it to an assistant

`claude mcp add --transport http vaultbags https://vaultbags.app/api/mcp`

For a client that takes a config file, the same server is two fields. The `type` is required: an entry with a `url` and no `type` is read as a local command and skipped.

```json
{ "mcpServers": { "vaultbags": { "type": "http", "url": "https://vaultbags.app/api/mcp" } } }
```

`https://vaultbags.app/api/mcp?tools=short` offers the twelve tools most questions need instead of all of them, which leaves more room in a small context. The whole REST contract is at `GET /api/openapi`.

## Rules

- Send only documented parameters: an unknown one returns 400 instead of being ignored.
- Do not poll faster than once a minute. The vault works on a 15-minute cycle and decides once a day.
- `mode: "fixed"` means an even split that day; `mode: "dynamic"` carries the day's mix and, once recorded, `receiptTx`.
- The day's weights (gold, spyx, usdy) are whole percents that add up to 100. Amounts in USD are informational.
- Nothing here predicts returns or is financial advice. Do not turn a past figure into a forecast.
