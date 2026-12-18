```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the sentences the fix added or rewrote, against the code at HEAD.

**MEDIUM: card 10, Tests, "every row here ends in a start through a loaded unit or in none, and spawns nothing"**
- The rows the fix kept unchanged don't guarantee this: "under a strand it runs", "a recorded own-user mode and a `serve off` stay" and the `RefuseLinger` row name no farm user.
- `newHarness(t, name, false)` on a first run records own-user mode (card 9).
- With serving on and the farm server unit not seeded active, `UnitStarts.OwnUserServer` starts a loaded unit only after `Probe`. `Probe` is nil here, so the real `probeOwnUser` execs `/opt/operator/lym` (`internal/peercli/cli_test.go:56`) in a tier0 test, which may spawn nothing (PATTERN-test-speed).
- Only the first row is seeded farm-server-active. The others need to say farm user, `serve off`, or a seeded unit.

**LOW: card 8 `PeerService` with card 10, "a peer service that reads `Outside` is reported running outside its unit, which takes over at the next boot"**
- Card 8 takes the lock "on every path but an active unit", which includes a machine not `Booted`.
- There, a second start reads `Outside`, and both card 10 and card 12 then say a unit takes over at the next boot. No unit exists on that machine.
- `OwnUserServer` starts directly on such a machine and never sets `Outside`, so "`PeerService` chooses the same way" does not hold on this path.

**LOW: card 12, "a loaded inactive unit with a directory in place of the server's pid file fails the outcome"**
- Card 8's `OwnUserServer` list never says an `ownUserServes` error is returned. It only says what happens when a server is read.
- The row depends on that return. Card 8 says `ownUserServes` itself returns the error, but not that `OwnUserServer` passes it on.

**LOW: card 11, "`runOffer`'s note that the sshd port moved goes … since an offer no longer changes a recorded port"**
- This holds for `SSHPort`. On an upgraded machine with `Record.SSH` set and no `SSHPort`, an `offer --ssh` with another port before `lym peer start` passes the refusal and records the new port as `SSHPort`.
- sshd still holds the old port (card 9: "keeps the port its peers' `gate.farm.ssh` names"), and no note now says it moved.

The other claims I checked hold:
- The tier0 sum of 3.2 s and the card 8 and card 10 estimates are consistent.
- `filelock.TryAcquire` exists in `lymnet/internal/filelock`, which `farmserve` and its test can import.
- `RestartPreventExitStatus` on the peer unit matches card 7's `RunningExit`.
- `farmServerBound` is used only by the spawn function card 12 deletes.

Tool calls:
1. Grepped `farmServerBound` and `TryAcquire` and read `filelock.TryAcquire`. My context did not show the constant's other uses or the lock helper.

No throwaway repositories were created.
