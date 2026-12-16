# Account ledger and hub account locks deadlock across processes

`account-ledger-lock-order` · Task · bug, claude, dobby · running · Code-Burler-Review

## Seen

On 2026-12-16 from 10:11:53Z, two lym processes on one machine deadlocked on two account locks, `lslocks` shows:

- `lym loom step` of a run on the `lyt` hub held `~/.local/state/lym/claude-accounts/ledger.json.lock` (write)
  and waited for the hub's `_bolt/.lym/claude/accounts.json.lock`.
- The same hub's dobby, `lym beam dobby`, held `_bolt/.lym/claude/accounts.json.lock` (write)
  and waited for `ledger.json.lock`.

The ledger is per user, so every other hub's dobby on the machine queued behind it,
and account choice stalled on every hub until the orch ended the step process.

## Idea

Take the two locks in one order everywhere: the hub's `accounts.json.lock` and the per-user ledger's,
or never hold one while taking the other.
The run finds each path that takes both and fixes the order, with a test that fails on the inverted order.
