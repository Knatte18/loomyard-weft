```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes, using concrete inputs.

**Functions and branches checked**

- `farmlisten` `update`, empty `FarmBinary`: returns false and a Provision follows. Correct.
- `update`, file missing (open error): `markDown` gives the "cannot read" cause, returns true, nothing sent. Correct.
- `update`, same build: returns false and the deferred close runs. Correct.
- `update`, other build: `markDown` runs before `sendBinary`, so the farm's later down `ProvisionState` overrides the listener's cause in `control`. Correct.
- `sendBinary`, 0-byte file: one empty chunk with `Last` set. Correct. Size 2×32 KiB + 24: offsets 0, 32768 and 65536, last marked. Correct. A short read, as when the file is truncated mid-send, returns an error and the connection closes. Correct.
- `relay.newRelay` and `State.DownReason` reorder: a down farm of another protocol names its own cause. Correct.
- `requestUpdate`, a second request: ignored. Correct.
- `requestUpdate`, non-hex SHA-256: logged; no mismatch set and no update. Acceptable, since the listener always sends hex.
- `requestUpdate`, own build: no-op. Correct.
- `requestUpdate`, other build while the farm drains: refused with `drainRefusal`, and the caller's leases are refused. Correct.
- `updater.begin`, refused build: the cause is returned with no `closeAt`. Correct.
- `begin`, within the bound: refused, and `closeAt(next)` closes the connection at `next`. Correct.
- `begin`, an update already pending: the caller joins `blocked` and is refused; `giveUp` or the restart closes it later. Correct.
- `begin`, `CreateTemp` fails: refusal, with no hold taken. Correct.
- `begin` lock order: `u.mu` → `sched.mu`, and `holdForUpdate` → `grant` runs only the update branch, which calls no answer callbacks. No deadlock.
- `receive`, chunk out of order: `giveUp` runs aside and the connection is closed. Correct.
- `receive`, past `maxUpdateBytes`: same handling. Correct.
- `receive`, decode error: same handling. Correct.
- `receive`, last chunk with a wrong digest: the update is given up and the file removed. Correct.
- `receive`, last chunk whose close fails: given up. Correct.
- `receive`, chunk after `giveUp`: `pending != p`, so it is ignored. Correct.
- `await`, connection lost before the binary is whole: `leave` → `giveUp`, and `await` returns on `over`. Correct.
- `await`, connection lost after the binary is whole: the update goes on. Acceptable.
- `await`, server ctx ends while waiting for provisions: releases provisions and gives up. Correct.
- `await`, probe fails: releases provisions, then `giveUp(refusal)`, which lifts the hold, closes the blocked connections and refuses the caller. Correct for the update itself; see finding 1 for the provision side effect.
- `scheduler.holdForUpdate` and `grantHeads` update branch, no holders at the hold: `updateIdle` closes at once. Correct.
- Update branch, last holder releases: `release` → `grant` closes `updateIdle`. Correct.
- Drain starts while an update is pending: the normal path refuses the queue, `updateIdle` never closes, and `await` ends on ctx when the drain stops the server. Correct.
- `endUpdateHold`: clears the hold and grants. Correct; a trim-hold label can read empty until the next weighing (a report-only inaccuracy).
- `machine.enterProvision`, `holdProvisions`, `leaveProvision`, `releaseProvisions`, one provision running at the hold: the idle channel closes when it leaves. Correct. Second update after a release: fresh state. Correct.
- `swap`, probe passes: `own` → previous, then new → `own`, then `Swapped` is recorded. Correct.
- `swap`, second rename fails: previous is renamed back, and the refusal is not recorded as for good. Correct.
- `swap`, first rename fails: refusal returned and nothing moved. Correct.
- `swap`, server ends during the probe: returns ("", ""). Correct.
- `probe`, exit 0 printing the right version: passes. Wrong version: refused naming the version. Exit 4: machine cause. Exit 5 or a crash: binary cause. Correct.
- `serveHeld`, swapped start with the lock held by another server: `ErrRunning`, exit 3. Correct.
- `serveHeld`, swapped start whose probe fails with a previous present: records the refusal, renames previous over `RunnerBinary`, restarts. Correct.
- `serveHeld`, swapped start whose probe fails with no previous: returns the joined error, exit 4, no loop. Correct.
- `serveHeld`, swapped start whose probe passes: no pairing is read and the stored ones are served. Correct.
- `serveHeld`, non-swapped start: forgets a refused build. Correct.
- `restorePrevious`, `Stat` fails with an error other than not-exist: the rename fails and the error is returned, so the bad binary stays. Acceptable; there is still a binary in place.
- `Run` → `restartAs`: lock released and pid file removed before the exec. Correct. Exec fails: returns the error and the process exits 1, with the new binary installed and the previous kept. Acceptable; the start script falls back to previous.
- `updater.connected`, swapped start: removes previous once. Non-swapped: no-op. Restored server (still swapped): previous already gone. Correct.
- `updateRefusal`, zero record: taken. Refused build: refused past the bound. Within the bound: refused until `swapped + every`. At exactly the bound: taken. Correct.
- `answerHandoff` join: forgets a refused build. Correct.
- `closeAt` when `until` has already passed: closes at once. Correct.
- `cmd/lymfarm` `serveOptions` and `serve` with `-test-fail-start` naming the own build: `ErrMachineProbe`. Correct. The flag reaches the probe through `Args`, and probe mode parses and ignores it. Correct.

**Findings**

1. MEDIUM, design — `internal/farmserve/provision.go:416-418` and `internal/farmserve/update.go:298`
   A caller whose Provision arrives while the swap holds provisions stays down for that whole connection, even when the swap fails and nothing restarts.
   - Its `provision` returns at once with "the farm server is restarting into an update; way forward: its next connection to the caller provisions it". `finishProvision` sets `c.down` permanently for that connection.
   - When the probe then fails, `await` calls `releaseProvisions` and `giveUp`. `giveUp` closes only the `blocked` (other-build) connections, not this one. No restart happens, so that caller never reconnects, and every lease it asks for is refused with a false way forward.
   - Evidence: `connection.go:231-251` (`finishProvision` sets `c.down`), `connection.go:292-305` (`queueLease` refuses on `c.down`), `update.go:306-329` (`giveUp` closes only `blocked`).

2. LOW, design — `internal/farmserve/provision.go:416-418`
   The early return in `provision` while a swap holds provisions skips `storeGo`, so the Go stream's staging directory is never removed.
   - The doc line above says "staging ... removed before it returns". The spool keeps filling from the caller's `GoData` frames until the connection ends.
   - After a failed swap, the directory stays until the next server start's `removeGoStaging`.
   - Evidence: `provision.go:412-424`, `connection.go:206-226`.

3. LOW, design — `internal/farmserve/update.go:369` and `update.go:387`
   The one-update-per-10-minutes bound is stamped only on a successful swap. A probe that fails, or an update given up mid-transfer, records no `Swapped` time.
   - A caller whose successive builds each fail the probe can hold every caller's new grants once per build, until the active runs end each time, with no 10-minute spacing.
   - Evidence: `update.go:115-125` (`updateRefusal` reads only `Swapped` and `Refused`), `update.go:180-213` (`begin` takes the hold).

**Tool calls**
- Read `provision.go:405-470` and `selfexec/binary.go:15-45`: my context lacked `provision`'s body past the diff hunk, and whether `FarmBinary` can return "".
- Grepped `openRAMRoot` and `mountTmpfs`: my context lacked how a restarted server mounts a RAM root that is already mounted.

I created no throwaway repositories.
