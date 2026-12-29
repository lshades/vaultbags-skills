# A holder's own vault

## A holder's own vault, signed in

When the MCP server's `tools/list` includes `get_my_vault`, `get_my_claims`, `get_my_performance`, `get_my_timeline`, `get_my_recap` and `get_my_badges`, they read the signed-in holder's own $VAULT position: what they can claim now, their claim history, how the position has done, everything they have claimed in real units with its worth when claimed and today, a month's recap (`get_my_recap` takes an optional `month`: `current`, `previous` or `YYYY-MM`, this month or one of the 12 before it), and their badges. The first call to one answers HTTP 401 with a `WWW-Authenticate` challenge, per the MCP authorization spec (protected resource metadata at `/.well-known/oauth-protected-resource/api/mcp`, authorization server metadata at `/.well-known/oauth-authorization-server`, PKCE S256, a client ID metadata document or dynamic registration). The person signs in with their own wallet on vaultbags.app, sees what the app can and cannot do, and approves; the client then retries the call. The access is read-only and bound to that one wallet: it cannot claim, sign, move funds or vote. The holder sees each connected app and ends its access, or every app's at once, at `https://vaultbags.app/oauth/apps`. The public tools never need a token.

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
