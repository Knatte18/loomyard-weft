# Lift the no-rate account cap while the five-hour window is near empty

Closes #481

Right after the weekly and five-hour windows reset, no task run started.
The only account was at 1 % of its five-hour window and 0 % of its week, yet it refused every session with
`no rate is measured on it yet, and 4 sessions run or are reserved on it, the most an account without one takes`.

An account with no measured rate is held to `claude.pacing.fallback_cap` sessions.
The cap used to lift only while the account's five-hour reading had reset since it was taken.
The first reading taken after the reset, at 1 %, armed the cap again, so it bound exactly when the most room was left.
After a reset nothing has run long enough to measure a rate, and nothing ran because no rate was measured.

## What changes

- A new machine pacing unit, `claude.pacing.fallback_from`, 50 by default, is the five-hour percentage used from which the cap holds.
  Below it, and still once the reading has reset since it was taken, the forecast alone bounds the account:
  a near-empty window has room for sessions whose rate is not measured yet, and the forecast takes over once one is.
  An account with no five-hour reading stays under the cap, since nothing shows its room.
  A value outside 0 to 100 is refused at load; 0 holds the cap at any use of a live reading.
- The cap's refusal names the sessions it counts by kind, running and reserved apart,
  such as `...the most an account without one takes: running build 2; reserved Darn-Write 1`.
  The account overview and `lym beam status` show this reason on their `next auto` line,
  so the operator can see what fills the count.

The code is in `internal/shuttleengine/claudeengine` (`forecast.go`, `pacing.go`, `template.yaml`),
with the package doc, `docs/reference/claude-accounts.md` and `docs/overview.md` updated.

## Design decisions

- The threshold is a config unit rather than a fixed number, beside the other machine pacing units.
  No reinterpretation ships: `claude.pacing.fallback_cap` keeps its meaning as a count, and the new unit only narrows when the count applies.
  A machine that wants the old hold at any use sets `claude.pacing.fallback_from` to 0.
- Idle orchs need no change to the count.
  A launch counts only while its last activity lies within the last ten minutes,
  so an orch waiting for input drops out of the count once it has been idle that long.
- The refusal names the counted sessions by kind and not by worktree.
  The forecast keys launches by kind and model alone, and the overview's active line already counts them the same way.

## To check by hand

- On a machine right after a five-hour reset, `lym beam status` shows the account admitting sessions with no rate measured,
  and dobby starts released tasks.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
