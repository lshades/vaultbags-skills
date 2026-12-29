---
description: Your own VaultBags vault (asks you to sign in with your wallet the first time, read-only)
argument-hint: "[claims | recap | history]"
---

Show the person their own VaultBags vault. Part asked for: $ARGUMENTS (empty means what they can claim now).

1. Call the matching tool: `get_my_vault` for what is waiting, `get_my_claims` for past claims, `get_my_recap` for a month, `get_my_timeline` for everything claimed over time. The first call opens a sign-in on vaultbags.app with their wallet; it is read-only and they can end it at https://vaultbags.app/oauth/apps.
2. If those tools are not offered, say that signing in is not available right now, and that https://vaultbags.app/claim shows what an address has waiting. Never ask for a private key or a seed phrase, for any reason.
3. Give amounts in real units first (grams of gold, SPY shares, USDY), then in dollars. To claim, they go to https://vaultbags.app/claim: nothing here can claim, sign or move funds.
