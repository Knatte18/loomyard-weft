```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F1 fix's changed code, branch by branch and test by test.

I found one minor edge and nothing that breaks a caller. The three changed pieces each have a test that the parent's red-check showed failing with the piece broken.

**LOW**: `internal/peercli/start.go`, `keepAndStart`, `units.Disable(ctx, netdirs.OwnFarmServerUnitName, mode != peerengine.ModeOwnUser)`
- **What changed:** with no farm role in own-user mode, nothing now stops a unit that is active or auto-restarting but never serves, such as a hung start or a crash loop under `Restart=on-failure`.
- **Why nothing else stops it:** the keeper sees `serving == false` and `farms == false` in `decideServerStep` and returns `stepLeave`. Before the fix, `lym peer start` and the join ran `disable --now` and ended it.
- **Scope:** it needs a server that is already broken when the role drops, and a reboot clears it, since the unit is disabled. `block` and `forget` already behaved this way through `disableFarmServer`.

Checked with no finding:
- **Stopping a disabled unit:** `StopOwnUserServer` still runs `disable --now` on a unit that is disabled but active. `ServerSteps.ready` passes because the unit file stays loaded.
- **Other callers:** `runStart` and the join reach `keepAndStart` through `readyMachine`, and farm-user mode still passes `stop == true`.
- **`lookAtRoots`:** the order of prune then clean, and the returned `ramEmptied` value, match the old loop.
- **`holdsDisk`:** it reads only fields that don't change while the server runs, and a failed listing counts as held.
- **Status record:** a `nil` `looked` channel is safe in both the send and the receive.
- **New tests:** the look row's clean-up leaves `cleanDue` false, so only the new `coversNoPeer` branch can remove the files.

Tool calls:
1. Read `ServerSteps.ready` and `unitState`, which my context held only as grep hits.
2. Grepped the callers of `keepAndStart` and `readyMachine`, which my context did not list.
