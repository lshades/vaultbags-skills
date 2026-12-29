---
description: What is new at the VaultBags vault since a moment
argument-hint: "[24h | 7d | YYYY-MM-DD]"
---

Tell what is new at the VaultBags vault. Since: $ARGUMENTS (empty means the last 24 hours).

1. Turn it into a time: `24h` or `7d` is that long before now, a date is used as it is.
2. Call the VaultBags tool `get_changes_since` with it as `since`. If this conversation already holds an answer from that tool and nothing was typed, use that answer's `until` instead, so nothing is told twice.
3. Tell each change in one line, newest first, with its link when it has one. Close with what holders claimed in that time, in grams of gold, SPY shares and USDY.
4. If nothing is new, say exactly that. Do not fill the gap with older news.
