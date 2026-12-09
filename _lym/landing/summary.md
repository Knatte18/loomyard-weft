# Keep seven-day headroom on the orchs' Claude account for the orchs

Every orch session runs on the account `beam.account` gives the prime or its beam.
Task sessions on `auto` pick by the pacing score, and admission lets a seven-day window run to its limit.
So when the orchs' account ranks first, for instance because its weekly window resets soonest,
task sessions can spend it to the limit while another account still has room, and the orchs then stop.

## What changes

- **New setting `claude.pacing.orch_reserve`**, a machine key, 85 by default, refused outside 0 to 100.
  With pacing on, an account the hub's orchs run on whose seven-day window is used past it is refused to a task session,
  as long as another logged-in account admits that session.
  When no other account admits, the hold lifts and the task session takes the orchs' account as before.
  A held account ranks first of the refusing ones, and the pick record names the refusal.
- **Where the hold applies:** a task worktree's launch pick, the run-start reservation, the launch-room wait,
  and the usage-limit switch.
  An orch's own session (prime or beam worktree) is never held.
  A pick with no worktree is not held either.
- **Which accounts are the orchs':** each account row now carries an `orch` mark.
  The row of the prime or a beam gets it when that worktree settles its row at a fresh launch.
  The accounts those marked rows run on are the reserved ones.
  A beam's row is removed with the beam, so its account stops being reserved.
- **`lym claude account show`** adds an `orch reserve:` line under each account the orchs run on.
  In a task worktree, its "a fresh auto session gets" line applies the hold.
- Docs: `docs/reference/claude-accounts.md`, `docs/overview.md` and the package doc describe the reserve and the key.

## Design decisions

- The orchs' accounts are read from the account rows, not from active session-ledger entries.
  A row outlasts an idle or briefly stopped orch, so the reserve holds while the orch has no recent activity.
  A row written before this change has no mark until that worktree's next fresh launch.
  Until then the reserve does not cover that account.
- The hold lifts only when no other candidate that holds a login admits.
  Otherwise a reservation could refuse a task while the only admitting account has no login.
- The hold runs after the expected-session-time fit check, so "another account admits" means it admits with that check included.
- The reserve applies only with pacing on, the same as every other pacing refusal.

## Tests

- `TestPrepare_SettlesTheRowAtLaunch` gets two new rows.
  In the first, account A is the orchs' (94 % weekly, resetting in an hour, so it ranks first) and B is at 90 %.
  A task session on `auto` takes B.
  In the second, the prime launches on `auto` under the same usage, takes A, and its row is marked as the orch's.
  The existing prime and beam rows now expect the mark.
- `TestClaude_ReserveAccount` checks that the run-start reservation goes to B while B admits,
  and falls back to A when B's five-hour forecast refuses.
- `TestClaude_ShowAccounts` checks that the reserve line appears once, under A, and that the next pick is B.
- The config test covers the new template value and the refusal of an out-of-range reserve.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
