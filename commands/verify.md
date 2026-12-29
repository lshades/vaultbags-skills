---
description: Check a VaultBags claim, a day's decision or the reserves against Solana
argument-hint: "<claim tx> | <YYYY-MM-DD> | reserves"
---

Check a VaultBags record for the person. What to check: $ARGUMENTS

1. Pick the check: a transaction signature is a claim (`verify_claim`), a date is that day's decision (`verify_decision`), the word "reserves" is what the vault holds (`get_proof_of_reserves`). With nothing given, ask which one.
2. Call that tool and report what it says: the record, whether the hash or root rebuilt from it matches the one stamped on Solana, and the link to that transaction.
3. Say plainly what this did and did not prove. The tool is the vault's own answer; a check that trusts nobody reads Solana from the person's machine. Offer the command for it, without running it unless they ask:
   - a claim: `npx vaultbags-cli@0.11.0 verify claim <tx>`
   - a decision: `npx vaultbags-cli@0.11.0 verify allocation <date>`
   - the reserves: `npx vaultbags-cli@0.11.0 verify reserves`
4. If something does not match, that is the finding: say it first and do not soften it.
