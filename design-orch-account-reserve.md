# Keep seven-day headroom on the orchs account for the orchs

`orch-account-reserve` · Task · feature, shuttle · running · Code-Burler-Review

## What was seen (operator, 2026-12-09)

Every orch runs on the hub's `beam.account` (A), and task sessions on `auto` pick by the pacing score.
On 2026-12-09 the score put task sessions on A at 94 % of its seven-day window, B at 90 %,
because A reset three hours earlier.
Admission lets the seven-day window reach its limit, so task sessions can use A up while B still has room.
The orchs then stop, and work halts until someone moves every orch to another account by hand.

## What was decided (operator, 2026-12-09)

The account the orchs run on keeps headroom for them: task sessions must not use it up.

## Idea

- An `auto` pick for a task session treats each account an orch of the hub runs on as refusing
  once its seven-day window passes a reserve threshold, a `claude.pacing` key, default 85 %;
  the session then takes another account, and falls back to the orch's account only when no other account admits.
- Orch sessions themselves are never held by the reserve.
- `lym claude account show` names the reserve on the account it applies to.
- A test shows a task session on `auto` taking B when A, the orch's account, is past the threshold and ranks first.
