# Lift the unmeasured-rate session cap while the five-hour window has room

Closes #481

## What changes

An account with no measured rate admitted at most `claude.pacing.fallback_cap` sessions, whatever its window held.
Right after the weekly and five-hour windows reset, that cap bound exactly when there was the most room:
no rate was measured because nothing had run, and nothing ran because no rate was measured.
Dobby then started no released task.

The cap now holds only while the account's five-hour reading is live and used to `claude.pacing.fallback_from` or more.
Below that, or once the reading has reset since it was taken, the forecast alone bounds the account.
An account with no five-hour reading stays under the cap, as before.

The cap's refusal also names the sessions it counts, each by its kind and hub, and for a reservation the worktree.
Running and reserved sessions are listed apart, such as `running build in models, orch in loomyard and reserved build in models/t1`.
The refusal text now carries that list, so the operator can see what to close.

## Design decisions

- **New key `claude.pacing.fallback_from`.**
  It is a machine key, 50 by default, and must lie in 0 to 100; `.nan` and out-of-range values are refused at load naming the key.
  At 0 the cap holds at any use, which restores the earlier behaviour for a live reading.
  The key is in the config template, `docs/overview.md` and `docs/reference/claude-accounts.md`.
- **Idle sessions.**
  No new rule counts idle orchs at a different cost.
  A session counts while its last activity lies within the existing active span of ten minutes,
  so an idle session leaves the count once that span has passed.
- **Helpers.**
  `fabriclayout.HubOfClaudeAccountsDir` inverts `ClaudeAccountsDir` to name the hub of a reservation.
  `ledgerEntry.activeOn` and `reservation.openOn` hold the per-account tests the forecast and the session lists share.

## Check by hand

- The change does not count idle orchs at a reduced cost, so an idle orch still counts until the active span passes
  (`internal/shuttleengine/claudeengine/sessionledger.go`).
  This relies on an orch idle at `awaiting-input` running no hooks that touch its activity stamp, which the diff does not show;
  confirm it holds.
- The refusal text now lists the counted sessions; confirm `lym beam status` shows it whole beside the count,
  since the status rendering is not in this diff.
- The default `claude.pacing.fallback_from` of 50 changes what an existing `claude.pacing.fallback_cap` setting does
  for an account whose five-hour window is under 50 % used;
  set `claude.pacing.fallback_from` to 0 to keep the cap at any use.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
