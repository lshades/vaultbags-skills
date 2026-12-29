# VaultBags agent skills

Skills for AI agents to read the [VaultBags](https://vaultbags.app) autonomous RWA treasury on Solana: today's frozen allocation and its on-chain receipt, live treasury stats, the market signals behind each decision, the certified Solana RWA registry, the Autonomy Score, and more. Read-only public data over HTTPS; no key, no auth, nothing here can move funds.

## Install

```bash
npx skills add lshades/vaultbags-skills
```

Works with Claude Code, Cursor, Codex and any `skills`-compatible agent. The same skill is also served from the protocol's own domain at [vaultbags.app/skill.md](https://vaultbags.app/skill.md), and the machine surface is discoverable at [vaultbags.app/llms.txt](https://vaultbags.app/llms.txt).

## Claude Code plugin

```bash
claude plugin marketplace add lshades/vaultbags-skills
claude plugin install vaultbags@vaultbags
```

Installs the VaultBags MCP server (`https://vaultbags.app/api/mcp`), the skill below and five commands:

| Command | What it does |
| --- | --- |
| `/vaultbags:today [date]` | the day's mix of gold, the S&P 500 and US Treasuries, and what moved it |
| `/vaultbags:new [24h \| 7d \| date]` | what is new at the vault since then |
| `/vaultbags:verify <claim tx \| date \| reserves>` | checks a record, and gives you the command that checks it against Solana from your own machine |
| `/vaultbags:xray <mint or ticker>` | whether a token is the address its issuer publishes, and what that issuer can do to it |
| `/vaultbags:mine [claims \| recap \| history]` | your own vault, after a read-only sign-in with your wallet |
 The public tools need no key. When the server offers the personal tools, the first one you call asks you to sign in with your wallet on vaultbags.app; that access is read-only and you can end it at any time at [vaultbags.app/oauth/apps](https://vaultbags.app/oauth/apps).

## What's inside

- `skills/vaultbags-vault-data`: the vault-data skill. A short guide with every question and where it is answered, and four chapters an assistant opens only when it needs them: every endpoint, checking a record, a holder's own vault, and asking in plain language.
- `commands/`: the five commands above.
- `.claude-plugin/` and `.mcp.json`: the Claude Code plugin and its marketplace (the MCP server, the skill and the commands).
- `server.json`: the server's entry for the official MCP Registry (remote, Streamable HTTP).

## More machine surfaces

- MCP server: `POST https://vaultbags.app/api/mcp` (JSON-RPC 2.0, Streamable HTTP)
- OpenAPI 3.1 spec: `GET https://vaultbags.app/api/openapi`
- Solana Agent Kit v2 plugin: `solana-agent-kit-vaultbags` on npm
- The Meter (live protocol numbers): `GET https://vaultbags.app/api/meter`

All data is informational. Nothing in these surfaces predicts returns, is financial advice, or can move funds.
