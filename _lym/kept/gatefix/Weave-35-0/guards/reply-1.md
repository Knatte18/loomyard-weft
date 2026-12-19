# Guard gate fix — reply 1

No fix made, and no commit: the report names no code failure.

## What failed

- Guard tier0 passed: 111 discovered, 111 passed, 0 failed (`.lym/verify/verify-22.log` holds no `--- FAIL`, `FAIL` or `panic:` line).
- Tier1 never ran.
  The gate could not place it: the farm on peer `septim` runs lym build `eb04cb4e8217`, this hub runs build `5853f43432d0`,
  and this machine holds no verified release.

## Left, with why

- **Tier1 placement on peer `septim`** — an infrastructure state, not a code fault.
  Clearing it takes an operator step outside any lym session:
  install the newer `lym` on the farm machine through the peer setup script that `lym peer start` writes,
  or let a newer signed release reach the farm, or connect another listed peer (`lym gate status` shows them).
  A fixer may take none of these steps.

A rerun of `lym gate test --gate darn-guards` on the current tree carried the tier0 pass and returned the same tier1 placement error.
The worktree is clean.
