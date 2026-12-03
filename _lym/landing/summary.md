# Update the claude-accounts reference for per-session auto picks

`docs/reference/claude-accounts.md` still described the earlier behaviour in the passages the per-session pick change left behind.
This change rewrites them to match the code as landed; no code changes.

## Changes

- **Rows.**
  The row records the latest launch's pick and decides no fresh `auto` launch, since each fresh `auto` launch picks anew by the forecast order.
  A worktree's creation only checks that its setting resolves.
  A resume stays on the account recorded in its session's run directory, and a record naming `default` or an unregistered account resolves afresh.
- **Launch check.**
  Every launch resolves the setting afresh, and the passage that had an `auto` row on an unregistered number take a new pick is removed.
- **Reservations.**
  A reservation is dropped by its launch's first status line call that carries activity, or lapses ten minutes after it is made.
  A new passage under Admission describes dobby's start admission:
  one ledger-lock hold judges and writes the reservation, a refusal shows as `account room on <account>`,
  the launch that takes it writes its kind and model, and only dobby's run starts are held.
- **Usage-limit switch.**
  The switch decides `auto` from the resolved setting, a pin included, rewrites the run directory's account record and updates the row.
  It never reuses an account the row already moved to.

## Design decisions

Wording follows the landed change's description; the code was not re-read for this change.

## Merge danger

**Door:** two-way
**Blast radius:** docs
