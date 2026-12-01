# Account thresholds spread sessions, and never block every account

`account-threshold-spreads-load` · Note · bug, claude

Depends on: [`claude-account-followups`](design-claude-account-followups.md)

## Operator decision (2026-12-01)

An account's window thresholds spread the load across accounts; they never block every account.
When every registered account is past a threshold, `auto` still picks one rather than leaving sessions with no account.

## Seen (2026-12-01)

`lym claude account show` reported both accounts with no headroom at once:
account 1 at 90% of its `seven_day` window against a threshold of 90%, "blocked until none",
and account 2 at 83% of its `five_hour` window against a threshold of 50%.
With `beam.account: auto`, no account had headroom, so a fresh session had no account to run on
until the orch raised account 2's threshold by hand.

## Idea

When no account is under its thresholds, `auto` picks the account with the most headroom left,
measured against the window's real limit of 100% rather than the threshold,
and refuses only an account whose window is spent.
The threshold then only orders accounts while one is still under it.
