---
name: vaultbags-vault-data
description: Read the VaultBags autonomous RWA treasury on Solana, machine to machine. Use when a task involves VaultBags or $VAULT (today's allocation, the daily briefing, treasury balances, on-chain decision receipts, the brain-vs-flat track record, market signals, the certified Solana RWA registry, the Autonomy Score / agent passport, The Meter, projects running on VaultBags), when you want to run its allocation model on your own market inputs, or when you want to ask the vault's analyst a natural-language question. Read-only public data over HTTPS; no key, no auth, nothing here can move funds.
---

# VaultBags vault data

VaultBags is an autonomous treasury on Solana (built on Bags). Trading fees are converted into tokenized gold (GOLD), the S&P 500 (SPYx) and US Treasuries (USDY) that holders claim directly. Every day at 00:00 UTC it reads live market data, freezes that day's buy proportions inside a strict 23-43% band per asset, and stamps the decision on-chain via a Memo transaction (Proof of Decision).

Everything below is read-only public data. There is no API key, no auth, no rate negotiation, and no endpoint that moves funds or signs anything.

## Start here (intent router)

Match the intent, go straight to the path. Detail for each lives in the section named in parentheses.

- What is the vault buying today? -> `GET /api/agent/todays-allocation`
- Is a holder payout real? -> `GET /api/agent/verify-claim?tx=<sig>` (Verify a payout yourself)
- Was today's decision honest? -> `GET /api/agent/verify-decision` (Verify the decision itself)
- What does the vault hold, and can I check it? -> `GET /api/agent/proof-of-reserves`
- Is a token's agent actually autonomous? -> `GET /api/agent/evaluate?mint=<base58>` (Score an agent without us)
- Run the allocation model on MY inputs -> `GET /api/agent/simulate?...`
- Help someone launch a token that pays its holders in RWAs -> `GET /api/agent/prepare-launch?...` (a link they finish and sign)
- Which certified RWAs exist on Solana? -> `GET /api/agent/rwas` (and `/api/agent/rwa?query=` for one)
- Is this the real token, and can its issuer freeze or take it? -> `GET /api/agent/xray?query=<mint>`
- Is the stock market open, and what has the S&P 500 on Solana done since it closed? -> `GET /api/agent/after-hours`
- What has the vault's agent done today, and what did it buy this week? -> `GET /api/agent/agent-diary`
- Ask a free-form question -> `POST /api/agent/ask` (Ask the analyst)
- Prove a paid call happened -> the `X-X402-Receipt` header, checked against `GET /.well-known/jwks.json` (Paid data products)
- Act for a holder with a burner, no keys -> Act for a holder, without ever touching their keys
- The whole machine contract at once -> `GET /api/openapi`; MCP menu at `POST /api/mcp`

Everything here is read-only public data; nothing moves funds or signs.

## Endpoints

Base URL: `https://vaultbags.app`

Prefer the REST mirror (plain GET, JSON back). The same tools are also served over MCP (Streamable HTTP, JSON-RPC 2.0) at `POST /api/mcp` for MCP-native clients. The MCP server also exposes prompts (one-click actions like `verify_payout` and `audit_agent`) and resources (addressable read-only snapshots like `vaultbags://proof/reserves`), so an MCP client shows a menu, not just a tool list.

| GET path | Returns |
| --- | --- |
| `/api/agent/todays-allocation` | Today's buy proportions, the band, frozen flag, rationale, on-chain receipt tx + Solscan URL. |
| `/api/agent/daily-briefing` | Today's public market briefing text, weights, receipt. |
| `/api/agent/treasury-stats` | Live per-asset balances and USD values, total value, total paid to holders, fees processed. `holdersCount` and `cyclesCount` are $VAULT's own; `protocolHoldersTracked` and `protocolCyclesExecuted` span every project integrated with the protocol. Locking is reported as two separate numbers on purpose: `activeLocks` counts lock contracts and `uniqueLockers` counts the wallets holding them, since one wallet can hold several contracts. |
| `/api/agent/decision-history?days=N` | Recent daily decisions with weights, rationale and receipts (N: 1-30, default 14). |
| `/api/agent/market-signals` | The quantitative signals behind today's allocation with per-asset reads (bullish/bearish/neutral), convictions and weights. |
| `/api/agent/brain-vs-flat` | Honest track record: the daily line versus a fixed even split, the edge reported win or lose. |
| `/api/agent/simulate?realYield=2.5&vix=28&...` | Runs the vault's allocation model on YOUR inputs; returns the weights it would choose, convictions and rationale. All params optional numbers: `realYield`, `breakevenInfl`, `dxyChangePct`, `goldMomentumPct`, `hyOas`, `vix`, `spx30dPct`, `tenYear`, `curve10y2y`, `fearGreed`. Deterministic: same inputs, same weights. |
| `/api/agent/prepare-launch?name=<name>&symbol=<ticker>&description=<text>` | Drafts a Bags token launch with VaultBags preconfigured and returns `launchUrl`, a link to the VaultBags launcher with those fields filled in, plus `nextSteps`. Optional `website` (https) and `twitter` (handle or profile). Text only: the person who opens the link adds the image, sets the fee share and any initial buy, and signs in their own wallet; nothing is launched, signed or spent by this call. A field that breaks the launch rules comes back in `problems`. |
| `/api/agent/projects` | Every treasury running on VaultBags (any Bags token can integrate). |
| `/api/agent/project-treasury?mint=<base58>` | One project's live treasury (claim/lock pools, USD values, split) by SPL token mint. |
| `/api/agent/evaluate?mint=<base58>` | Evaluate ANY token running on VaultBags as an agent: Autonomy Score, passport and treasury. The score splits into `protocolScore` (guarantees every VaultBags agent inherits) and `projectScore` (what that token earned itself). A fresh launch reads high on the protocol side and 0 on its own, so never read the composite alone as a track record. |
| `/api/agent/vault-docs` | Condensed protocol documentation and live surface links. |
| `/api/agent/rwas?category=&issuer=` | The certified registry of openly transferable tokenized RWAs on Solana (gold, US Treasuries, US equities/ETFs), every mint verified against the issuer's own domain. Filters optional: `category` (gold, treasury, equity-index, equity), `issuer` (backed, ondo, oro). |
| `/api/agent/rwa?query=HOODx` | One certified RWA resolved by symbol or exact mint: verified identity, a live market read, and for tokenized equities the underlying's oracle price plus the token's premium/discount (`premiumPct`). Use it to avoid impersonator mints. |
| `/api/agent/xray?query=<mint>` | Any Solana token, by mint: whether it is the address its issuer publishes or only shares its ticker, and what its own account lets the issuer do to holders (move or burn, freeze, pause, run code on transfers, charge a fee, create more), plus price, pool depth and the premium of a tokenized stock. Facts from the chain, never a safety verdict. |
| `/api/agent/after-hours` | The S&P 500 on Solana (SPYx) while the New York Stock Exchange is closed: whether it is open now and when that changes, the token's move since the last close, and the record since March 2026 of how much of its path happened with New York closed and with it open. Also every dividend reinvested into SPYx and how many SPY shares one SPYx stands for now. Describes the past, predicts nothing. |
| `/api/agent/agent-diary` | What the agent did each day of the last week: the mix it chose and sealed, what it bought and delivered to holders, claims sealed, liquidity added, its rounds. One sentence per act, with the Solana transaction behind it, and the last 30 days in four figures. |
| `/api/agent/protocol-meter` | The Meter: the protocol's consolidated live numbers (treasury value, lifetime throughput, decision receipts, agent earnings, locked supply), each section with its verification URL. |
| `/api/agent/autonomy` | The vault agent's Autonomy Score and the verifiable facts behind it. |
| `/api/agent/autonomy-spec` | The Autonomy Score's own rules: dimensions, weights, formulas, input sources and how verifiable each one is. Versioned. |
| `/api/agent/passport` | The agent's portable machine-readable passport (identity, capabilities, surfaces, receipts). |
| `/api/agent/rwa-performance` | The vault's real cost basis and return per RWA position since purchase, in USD and SOL terms, from reconstructed on-chain swaps. |
| `/api/agent/shadow-vs-brain` | The shadow language model's daily allocation calls measured against the deterministic model alone and an even split. `say` reports whether its call also leans the day's purchase mix (a share of the way toward it, never more than `capPoints` per asset) or null when it is measured only. |
| `/api/agent/recent-cycles?limit=5` | The latest distribution cycles with their on-chain receipts (limit 1-20). |
| `/api/agent/monthly-reports?months=12` | The agent's closed books, one per calendar month, each committed on-chain (months 1-24). |
| `/api/agent/proof-of-reserves` | Proof of Reserves: the reserve wallets, their certified issuers and their on-chain balances, plus the decision receipts and value paid to holders, and what each asset's issuer can do to it (`issuerControlsText`: move or burn from any account, freeze, pause transfers, a program on every transfer), read from the asset's own mint. Balances are read in one request and returned with the Solana `slot` they were read at, so the total is reproducible digit for digit rather than approximately; `reconciliation` reports any divergence instead of smoothing it. |
| `/api/agent/treasury-history?days=<N>&points=<P>` | The treasury's value and per-asset balances over time. Samples are spread across the WHOLE window, not taken from its newest end, so a 90-day request describes 90 days. Descriptive history, never a projection. |
| `/api/agent/holder-distribution` | How many distinct wallets hold the token (not token accounts; protocol wallets and pools excluded), how that changed over a day and a week, how many are locking, and how concentrated supply is across the largest wallets. Aggregates only, no addresses. Concentration is null rather than approximated when the scan behind it could not complete. |
| `/api/agent/recent-activity` | Recent trading in aggregate for the last day and week: trades, buys, sells, and distinct buyers, sellers and traders. `truncated` marks a window whose counts are a floor rather than a total. |
| `/api/agent/payout-integrity` | Every holder payout ever recorded, looked up on Solana and counted: confirmed by the chain, rejected by it, or no longer carried in the answering node's history. Recomputed on read, so it never goes stale. `allLanded` is true only when every payout was found AND accepted, because "not found" is a fact about the node and never counts as success. If the ledger or the chain cannot be read in full, no partial figure is served. |
| `/api/agent/lock-tier?days=<N>&wallet=<addr>` | The tier a lock term reaches, and the tier a wallet currently holds. Both parameters optional and independent; with neither, the tier table. The tier comes from the TERM signed for, measured from the lock's on-chain creation to its unlock. It is derived on read, never stored, and grants nothing: the boost multiplier does not read it, and the same term reaches the same tier at any balance. |
| `/api/agent/verify-claim?tx=<sig>` | Verify one holder claim against the on-chain Merkle root: the committed record, its proof, the day's root, and the on-chain memo that stamped it. |
| `/api/agent/lock-boost?amount=<N>` | Lock boost estimate with live data: current % of circulating locked, the shared multiplier (the payout formula, capped 1.5x), and both values after locking N more tokens. Omit `amount` for the current state. |
| `/api/agent/verify-day?period=<YYYY-MM-DD>` | Verify a whole day of the claim ledger: every committed claim, the root rebuilt live, the root stamped on Solana, whether they match, and the treasury signer to check. Omit `period` for the latest stamped day. |
| `/api/agent/verify-decision?date=<YYYY-MM-DD>` | Verify one daily allocation decision against the hash stamped on-chain that day: the payload the receipt commits to, both hashes, the anchoring transaction, and the wallet that must have signed it. Omit `date` for today. |
| `/api/agent/liquidity` | The liquidity the protocol has built into its own pool, and whether any of it can be withdrawn. `lock.allLocked` is read from the pool position itself and is true only when it reports zero unlocked liquidity, so nobody can take any of it out, including the protocol. Two money figures that are not interchangeable: `builtIntoLiquidity` is a cost basis, each deposit priced at the hour it happened, which does not move with the market; `positionNow` is what that liquidity represents at current prices, which does. `feesCompounded` is what the locked position earned from trades and had put straight back in. Rebuilt from one public wallet's full history on Solana, with every total recomputed rather than stored, so all of it can be recomputed from Solana. `readAt`, `positionReadAt` and `positionNow.pricedAt` state when the record, the position and the prices were read; quote them with the figures. |
| `/api/agent/supply` | Both figures that go by "supply", because using the wrong one silently produces a wrong percentage. `marketSupply` is the total minted, which is what market caps are computed against and what the rest of the ecosystem reports, since tokens in a pool are still tradeable by anyone. `distributedSupply` subtracts the pool authorities' balances and is what holder shares, the leaderboard and the lock boost use, because tokens inside a pool belong to no wallet that can claim. |
| `/api/agent/raffle` | The holder raffle's public state: window, weighted ticket total, participant count, prizes and claim grace. Tickets are weighted by how long a holder actually held across the window rather than by a balance at one instant, so buying just before the close buys none, and locked tokens count. The draw's randomness comes from a public beacon round recorded when the ticket list is frozen and emitted only after it, so the number does not exist while the list can still change. This returns totals only. Once entries close, the frozen list (every wallet and its ticket weight) is published at /api/raffle/entries?drawId=<id>, so anyone can recompute its hash and the winners. |
| `/api/agent/strategies` | Every vault strategy: the four presets (Classic, Growth, Hard Money, Income) plus each distinct strategy a live project has frozen. A strategy is a signed selection of 2-4 certified real-world assets, each at least 15%, identified by the hash of that selection. Presets run as live paper strategies whose daily decisions are frozen and stamped on-chain before any project adopts them, so the track record is verifiable rather than narrated. |
| `/api/agent/strategy?strategy=<id-or-key>` | One strategy in depth: its signed asset selection with base weights, which tokens adopted it, and its recent daily decisions with per-day weights, convictions and on-chain memo receipts. Accepts a preset id (`classic`, `growth`, `hard-money`, `income`) or a 64-hex strategy key. |

The OpenAPI 3.1 spec for all of the above: `GET /api/openapi`. Discovery text: `GET /llms.txt`.

## Verify a payout yourself (no trust required)

Every holder claim is a leaf in a daily Merkle tree whose root is stamped on-chain. You verify a payout without trusting this API: `GET /api/proof/claim/<tx>` returns the claim's committed record, its Merkle proof, the day's root and the on-chain memo; `GET /api/proof/claims/<YYYY-MM-DD>` returns the full committed set so you can rebuild the root yourself and confirm nothing was hidden or altered. The day's anchor must be a successful transaction signed by the treasury (below) carrying exactly `vaultbags:claims:v1:<YYYY-MM-DD>:<number of claims that day>:<root>`, every field rebuilt by you, and it must have landed after that day ended. A self-contained script (no dependencies) does all three checks and reads the anchor from Solana: `curl -s https://vaultbags.app/verify-claim.mjs > verify-claim.mjs && node verify-claim.mjs <claim_tx>`.

The monthly closed books verify the same way: `GET /api/reports/<YYYY-MM-01>` returns the exact stored payload plus its receipt, and its sha256 is committed in a treasury-signed memo that reads exactly `vaultbags:monthly:v1:<YYYY-MM-01>:<hash>`, landed after that month closed. Recompute it yourself with `curl -s https://vaultbags.app/verify-report.mjs > verify-report.mjs && node verify-report.mjs <YYYY-MM-01>`.

## Verify the decision itself (no trust required)

Payouts describe what already happened; the decision receipt covers what the agent chose to do, before it acted. Each UTC day the frozen allocation is hashed and stamped on-chain in a treasury-signed memo. `GET /api/proof/decision/<YYYY-MM-DD>` returns the exact payload that hash commits to (the date, the three weights, and the market signals the model read), the hash recomputed live from the stored record, the hash written at stamping time, the anchoring transaction, and the wallet that must have signed it; `GET /api/proof/decisions` indexes the days on record and marks which carry an anchor. Serialize the payload canonically (sort object keys recursively, keep arrays in order, skip undefined, serialize primitives with `JSON.stringify`) and sha256 the UTF-8 string: it must equal the stamped hash, and the memo read from Solana must be exactly `vaultbags:alloc:v1:<YYYY-MM-DD>:g<gold>s<spyx>u<usdy>:<hash>`, rebuilt from what you hashed, in a transaction signed by the treasury (below) that landed on that UTC day. A memo signed by any other wallet proves nothing, and neither does the right memo stamped after the day it governs: that is a backfill. A self-contained script does it end to end and reads the anchor straight from an RPC of your choosing: `curl -s https://vaultbags.app/verify-decision.mjs > verify-decision.mjs && node verify-decision.mjs <YYYY-MM-DD>`.

Per-strategy decisions verify the same way: `GET /api/proof/strategy/<YYYY-MM-DD>/<preset-or-key>` returns the stored fields that strategy's receipt commits to (the raw signed selection, the day's per-mint weights and convictions), the payload built by the published rules, the stored hash, the reconstructed memo text (`vaultbags:strategy:v1:<date>:<key>:<hash>`) and the expected signer; the anchor must be signed by the treasury and have landed on that UTC day.

Once a record is stamped, it is also signed with a post-quantum key, within hours of its stamp. The daily decision, each strategy's daily decision, each day of claims and each month's and year's books are signed with SLH-DSA-SHA2-128f (FIPS 205), NIST's hash-based signature standard, based on SPHINCS+ and chosen in NIST's post-quantum cryptography standardization, over the UTF-8 text `vaultbags:pq:v1:` followed by the record's memo: the same text the treasury stamped on Solana. `GET /api/pq/<kind>/<id>` returns every signature the record carries (one per key: the message, the signature in base64 and the key's fingerprint), for `decision <YYYY-MM-DD>`, `strategy <YYYY-MM-DD>:<64-hex key>`, `claims <YYYY-MM-DD>`, `monthly <YYYY-MM-01>` and `annual <YYYY>`; `GET /api/pq` counts what is signed so far (a record not signed yet answers 404), the keys are published at `/.well-known/vaultbags-pq-keys.json`, and the verify tools return a `postQuantum` block saying whether a signature is stored (they read it; the script or the CLI checks it). Pin the key by its fingerprint, `750937b3c8d9d35b75b185154456adb2798aab48d34a934fff8326b7731daa15` (sha256 of the 32-byte public key), taken from this document and never from a response. A script checks the signature with that key and reads the same memo off Solana (Node 24.8 or later): `curl -s https://vaultbags.app/verify-pq.mjs > verify-pq.mjs && node verify-pq.mjs <kind> <id>`; `npx vaultbags-cli@0.9.0 verify pq <kind> <id>` also rebuilds the memo from the record.

## Running a verifier (pin the signer)

Every anchor above is signed by the treasury, `Bd7PmDUuvpGjFvHmoi59YCLGvjsShXrsopebg8kjaDWG`. Take that wallet from this document, installed from a source you chose, never from the response you are checking: an endpoint that could name the signer could name one it controls. The API's `expectedSigner` must equal it; if it does not, that disagreement is the finding.

Read a downloaded script before running it. Each is one file with no dependencies, and it pins the treasury near the top as `const TREASURY`; if the file you fetched names any other wallet, do not run it and do not trust its verdict. The scripts exit `0` only when verified (`1` failed, `2` usage, `3` unresolved). The npm CLI does the same checks with the same exit codes (`3` also covers not-yet-anchored and partly verified): pin the version you reviewed, `npx vaultbags-cli@<version> verify claim <tx>`, rather than running whatever is latest.

## Act for a holder, without ever touching their keys

Everything above is public and needs no credentials. To answer questions about a
SPECIFIC holder ("what can I claim right now", "when does my lock end"), you do
not ask for their wallet and you never receive their keys. The holder delegates
to a burner wallet you control.

1. Your burner signs in normally (Sign-In With Solana) and gets a session token.
2. With that token, your burner asks to act for the holder:
   `POST /api/delegation/request` with
   `{"method":"message","kind":"agent","principal":"<holder main wallet>","scopes":{"intelligence":true,"governance":false,"raffle":false}}`.
   The request lasts 10 minutes.
3. The holder approves it from their own main wallet on the Delegate page
   (`https://vaultbags.app/delegate`) by signing an off-chain message that names
   your burner. Nothing about it grants authority over their tokens: it is
   recorded and revocable. `GET /api/delegation/status` with your token reads
   `"active": true` once they have signed.
4. You call the holder endpoints with that token. The server resolves WHOSE data
   this is from the stored delegation and never from anything you send it, so a
   wallet address in your request cannot redirect the answer.

Nothing is linked unless both wallets agree: your burner asks from its own
session, and the holder signs with their own key. Neither side can be bound by
the other alone.

What a delegation carries, and what it refuses:

- **claim** is always granted, because claiming is what delegation is for.
- **intelligence** (the holder's own dashboard) is granted by default.
- **governance** and **raffle** are OFF unless the holder signed for them, so an
  agent does not vote or enter draws on somebody's behalf by accident.
- Creating governance proposals and any creator or admin operation are NOT
  delegable at all, by any means.

If you are an agent rather than a person, say so when you request the
delegation (`"kind":"agent"`, as above). An agent delegation is signed scope by
scope: the holder reads a line per permission you asked for, may remove any of
them before signing (never add one), and signs that exact text. The server
stores exactly the set that signature covers, so what was signed is what is
enforced. Ask only for what you need: claim is always included, intelligence is
included unless you set it to false, and governance and raffle are granted only
if you ask for them and the holder keeps them. Only the signed message flow
supports this, because a payment cannot express a list of scopes.

The guard that matters is on the money, not on the paperwork: for a claim, the
destination is always the holder's own wallet, derived on the server and bound
to the exact transaction they approved. Your burner pays the gas and the account
rent, and cannot receive the assets even if it builds the request itself.

The holder is never locked in. They can revoke with their own signature at any
time, without your cooperation and without connecting to anything you control,
and delegating to somebody else revokes you automatically.

## Ask the analyst (natural language)

`POST /api/agent/ask` with JSON `{"question":"<3-500 chars>"}` returns a natural-language answer grounded in the same read-only data. Free lane is rate-limited per caller per day. When exhausted (and the paid lane is live) the endpoint answers HTTP 402 with x402 payment requirements (USDC on Solana, commit-reveal memo binding); `GET /api/agent/ask` shows those requirements without spending anything. The 402 `accepts[]` lists every option currently offered, including a prepaid credit pack when available: one payment mints a one-time credit token, spent on later calls via the `X-CREDIT-TOKEN` header with no further transactions. One settled payment buys exactly one answer (or one pack), and paying callers get rolling conversation memory. Pricing: `https://vaultbags.app/pricing`.

When a 402 also carries a `PAYMENT-REQUIRED` header, the same terms are offered in the x402 v2 standard and any x402 v2 client can pay with no VaultBags-specific code: sign the USDC transfer without sending it and retry the same request with the `PAYMENT-SIGNATURE` header. The facilitator named in the requirements checks the payment against those exact terms before the work starts and sends it only once the response is ready, so a request that fails before then costs nothing; the response carries `PAYMENT-RESPONSE` with the settled transaction. A 503 with `Retry-After` on that lane means the settlement is still landing: retry with the same `PAYMENT-SIGNATURE`, never a new payment. Credit packs are bought through the native lane.

## Score an agent without us

`GET /api/agent/autonomy-spec` publishes the Autonomy Score's own rules: every dimension with its weight and scope, the formula behind each 0-100 sub-score, which endpoint each input comes from, and how independently verifiable that input is. Some inputs are anchored on-chain; one is our own assertion and says so.

Fetch `GET /api/agent/autonomy` for the raw facts, apply the published formulas, take the weighted mean over the active weights, and compare with the score in that same response. If the two disagree, we are wrong and that is the finding. The spec is versioned, and scores computed under different versions are not comparable.

## Install it in one line

`claude mcp add --transport http vaultbags https://vaultbags.app/api/mcp`

For a client that takes a config file, the same server is two fields. The `type` is required: an entry with a `url` and no `type` is read as a local command and skipped.

```json
{ "mcpServers": { "vaultbags": { "type": "http", "url": "https://vaultbags.app/api/mcp" } } }
```

## A holder's own vault, signed in

When the MCP server's `tools/list` includes `get_my_vault`, `get_my_claims`, `get_my_performance`, `get_my_timeline`, `get_my_recap` and `get_my_badges`, they read the signed-in holder's own $VAULT position: what they can claim now, their claim history, how the position has done, everything they have claimed in real units with its worth when claimed and today, a month's recap (`get_my_recap` takes an optional `month`: `current`, `previous` or `YYYY-MM`, this month or one of the 12 before it), and their badges. The first call to one answers HTTP 401 with a `WWW-Authenticate` challenge, per the MCP authorization spec (protected resource metadata at `/.well-known/oauth-protected-resource/api/mcp`, authorization server metadata at `/.well-known/oauth-authorization-server`, PKCE S256, a client ID metadata document or dynamic registration). The person signs in with their own wallet on vaultbags.app, sees what the app can and cannot do, and approves; the client then retries the call. The access is read-only and bound to that one wallet: it cannot claim, sign, move funds or vote. The holder sees each connected app and ends its access, or every app's at once, at `https://vaultbags.app/oauth/apps`. The public tools never need a token.

## Use it from an OpenAI-compatible client

Already speak the OpenAI chat API? Point any client at base URL `https://vaultbags.app/api/v1` with model `vaultbags-agent` (Cursor, Cline, Continue, the `openai` SDK). `GET /api/v1/models` lists it.

It is a facade, not a second door: every request forwards to `/api/agent/ask`, so the lanes, the daily limits, the x402 settlement and the prompt-injection filter are the same ones described above. The API key field is optional and is passed through, so a VaultBags session token there buys a holder's higher allowance; a placeholder key is harmless. Streaming is not supported yet and is refused explicitly rather than faked, and `usage` is reported only when the agent actually returned token counts.

## Paid data products (same x402 flow)

`GET /api/agent/ledger`: the ledger, the complete receipted decision history (every daily allocation since inception with raw signals, convictions, drivers, rationale and its on-chain receipt) plus the brain-vs-flat and shadow measurement series, one machine-readable export. `GET /api/agent/rwa-registry-live`: every certified RWA with a live market read in one call. Both answer 402 with their exact requirements when called bare, and accept `X-PAYMENT` or `X-CREDIT-TOKEN` (and `PAYMENT-SIGNATURE` whenever the 402 carries a `PAYMENT-REQUIRED` header).

Every response settled on-chain (ask, the ledger, the registry batch; paid with `X-PAYMENT` or `PAYMENT-SIGNATURE`) carries an `X-X402-Receipt` header: a short RS256 JWT stating what was paid (`tx_hash`, `payer_wallet`, `amount` in USDC atomic units, `pay_to`, `asset`, `resource`, `network`, a unique `jti`, `exp`), signed by the vault and verifiable offline against `GET /.well-known/jwks.json` with no call back to the vault. It also names what the call delivered (`delivery`): for an answer, `question_sha256` (the question with surrounding whitespace removed; not salted, so it does not hide a question someone can guess), `answer_sha256` (the answer exactly as served) and `tools`, the tools whose results the agent read (`tools_incomplete: true` when a read could not be named); for an export, `content_sha256` over the body canonicalized (keys sorted recursively, arrays in order, RFC 8785's canonical form). The on-chain transaction stays the source of truth; the receipt is its portable, signed wrapper, and with the delivery it also proves which answer that payment bought. A receipt is issued for an hour, and its signature can be checked while the key that signed it is published. `npx vaultbags-cli@0.9.0 verify receipt <jwt> --body=response.json --question=question.txt` checks the signature, the claims, that the saved response and question are the ones delivered (an answer checked without its question is only partly verified), and asks the chain that the transfer actually landed where the receipt says. Credit spends carry no receipt (there is no per-call transaction to point at).

## Usage notes

- Query params are validated against a published schema; an unknown key returns 400 rather than being ignored. Send only documented params.
- Responses are cacheable (30-60s). Do not poll faster than once per minute; the underlying data moves on a 15-minute treasury cycle and a once-daily decision.
- `mode: "fixed"` in the allocation response means the vault is buying an even split that day; `mode: "dynamic"` carries the frozen tilt and, once stamped, `receiptTx` (verify it independently at the `receiptUrl` Solscan link).
- The daily allocation's weight fields (gold, spyx, usdy) are integer percents inside the 23-43 band summing 100; a strategy's per-asset weights follow the bounds signed with that strategy instead. USD fields are informational display values.
- Everything is informational. Nothing in these responses predicts returns, is financial advice, or can be used to move funds.

## Example

"What is the vault buying today and why?" is one call:

```
GET https://vaultbags.app/api/agent/todays-allocation
```

Answer from `weights` + `rationale`, and cite the on-chain receipt via `receiptUrl` when present. For deeper "why", add `/api/agent/market-signals`. To check whether a Solana mint is a genuine tokenized stock before touching it, use `/api/agent/rwa?query=<symbol or mint>`.
