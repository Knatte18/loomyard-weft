# Keep seven-day headroom on the orchs' Claude account for the orchs

Every orch runs on the account the hub's rows of the prime and the beams name, and task sessions on `auto` pick by the pacing score.
Admission lets an account's seven-day window reach its limit, so task sessions could use up the orchs' account while another account still had room.
The orchs then stopped, and work halted until someone moved every orch to another account by hand.

Now a task session passes over an account the hub's orchs run on once its seven-day window is used past a reserve,
while another logged-in account admits the session.
With no such account the session takes the orchs' account, as before.
An orch's own session is never held by the reserve.

## What changes

- New key `claude.pacing.orch_reserve`, default 85, the seven-day percentage past which the reserve holds.
  `resolvePacing` refuses a value outside 0 to 100, like `five_hour_target`.
  The key is documented in `template.yaml`, `doc.go`, `docs/reference/claude-accounts.md` and `docs/overview.md`.
- The account file's row of the prime or a beam now carries `orch: true`, written when the row is settled.
  The reserve covers the accounts those rows run on; a task's own row never marks one.
- `holdOrchReserve` in `pickorder.go` turns an admitting, reserved account past the threshold into a refusing one,
  ranked first among the refusing, and only when another logged-in account admits.
  `pickCandidate` gains `weekUsed` to carry the seven-day use.
- The reserve applies to a task worktree's `auto` pick (`pickRow`), to its reservation (`admitAndReserve`),
  to the usage-limit switch (`SwitchAccount`), and to the order `AccountOrder` returns.
  The switch ignores the excluded account when it looks for another that admits.
- `lym claude account show` adds an `orch reserve:` line under each account the hub's orchs run on, while pacing is on.
  Its closing "next pick" fact also holds the reserve in a task worktree.

## Design decisions

- The reserve is a soft hold, a ranking rule and not a refusal: a task session still lands on the orchs' account when nothing else admits,
  so work is never stopped by the reserve alone.
- With `claude.pacing.enabled` false the reserve is off with the rest of pacing.
- The orchs are identified by the `orch` mark on account rows, not by a letter list, so a hub that moves its orchs to another account moves the reserve with them.
- Only the seven-day window counts; the five-hour window is left to the existing forecast.

## Tests

- A task session on `auto` takes account B when A, the orchs' account, is past the threshold and ranks first (`accountrow_test.go`).
- Further cases cover the reservation (`accountreserve_test.go`), the verb output (`accountverbs_test.go`) and the config default (`config_test.go`).

## To check by hand

- Not run against live accounts: on a hub whose orchs share an account, set `claude.pacing.orch_reserve` low and confirm `lym claude account show` in a task worktree names the reserve and picks the other account.
- `AccountOrder` and `admitAndReserve` now read the account file on each call, which adds one file read to each.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
