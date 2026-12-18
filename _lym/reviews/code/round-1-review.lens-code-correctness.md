```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input each.

## Per function or branch: the case run, correct or not

**`lymnet/peerengine/login.go`**
- `LoginScript` with a word other than `release-install` (for example `start`): it execs `lym farm entry "$peer"` and `SSH_ORIGINAL_COMMAND` is kept. Correct.
- `LoginScript` with `trusted == nil`: refuses with a way forward. Correct.
- No `openssl`: refuses. Correct.
- A payload member missing, a symlink member, or a directory member: GNU tar exits non-zero or the `-L`/`-f` loop refuses. Correct.
- Empty signature, or a release signed by another key: `openssl pkeyutl -verify` fails and the script refuses. Correct; the test covers both.
- `field()` given `platform`, `lym_sha256`, `serial` against `json.Marshal` output (no spaces, the three keys unique at top level), and a missing key (returns "", the comparison fails and it refuses). Correct.
- A lym whose SHA does not match the manifest: refused. Correct.
- The plugin tar is never checked against `PluginTreeHash` (left to the affected-set lens and the handler).
- `flock -w 60 8` fails after `serverLockLines` has already ended the server, or one of the `mv` steps fails under `set -e`. **Not correct (F1).**
- First install with no `release` directory and no `lym`: the `[ -f ]` and `[ -d ]` guards skip. Correct.
- `WriteReleasePayload` with a nil signature (writes a zero-size member), a missing plugin file (returns an error) and a short read (`CopyN` errors). Correct.

**`lymnet/farmlisten/deploy.go`**
- `Deploy.lock(false)` while another hub holds the lock: `TryAcquire` returns `(nil, false, nil)`. Correct.
- `lock(true)` blocks with no cancel (F9).
- `readRecord` on a missing file returns false. On a corrupt file it warns and returns false (F5).
- `keptSerial` with no lym, or with no signature: reports nothing kept. Correct.
- `keep` when `copyExecutable` fails: the signature is already gone, so nothing counts as kept. That stays consistent.
- `keepServed` while a deploy holds the lock: skips. Correct.
- `deployRelease` with nothing kept, and with `unusable` set: returns false, so the release goes over the link. Correct.
- `deployRelease` while `busy`: starts nothing and only marks the farm down. Correct.
- `runDeploy` when `heldRelease` errors or holds nothing, kept ≥ serial, or failed ≥ serial: returns silently. **Not correct (F7).**
- `runDeploy` when the install fails: **not correct (F1).**
- `runDeploy` when the listener ends or crashes during the install: **not correct (F2).**
- `resumeDeploy` when another hub cleared the pending record while this one waited for the lock: does nothing. Correct.
- `checkDeploy`, check passed: keeps the release if still held and removes the pending record. Correct.
- `checkDeploy`, ctx ended during the check: leaves the pending record. Correct.
- `checkDeploy`, check failed: if the failed record cannot be written it only warns (F5).
- `checkDeploy`, ctx ends during the swap back: **misreported (F4).**
- `swapBack` with nothing kept, or with an unreadable kept release: reports the swap back as failed. Correct.
- `startAndCheck` when `Start` fails transiently: counted as a failed check, and the release is never sent again (F3).
- `startAndCheck` when the server never connects (timer fires): the cause names the bound. Correct.
- `await`/`sawRunning` with a Hello naming a different serial, and a Hello arriving before the await: the channel stays open; `fresh` clears the earlier sighting. Correct.
- `installOn` when the login refuses: the error carries the login's stderr. Correct.
- `installOn` when `WriteReleasePayload` fails: **the cause is lost (F6).**

**`lymnet/farmlisten/update.go` and `run.go`**
- `report` with failed = 40, held = 40, running = 30: no push, and the cause names 40. Correct.
- `report` with failed = 41, held = 40, running = 30: the cause wrongly says 40 failed (F8).
- `report` with no deploy for the peer: `failed = 0`, unchanged behaviour. Correct.
- `Run` order of shutdown: `stop` runs first, then `serving.Wait`, then `deploying.Wait`. Correct.
- `Run` with a pending record at start: resumes the check, marked busy before any connection is served. Correct.
- `Run` shutdown while waiting on another hub's lock: blocks (F9).

**`lymnet/peerengine/setup.go`**
- `serverLockLines` and `installServerScript`: same lines, with the retry text as a parameter. Correct.
- `renderSetupScript` with no trusted key: the login refuses every install. Correct.

**`internal/gatecli/farmdeploy.go`**
- `farmDeploys` with an own-user peer, a destination that does not parse, or another user: skipped. Correct.
- `farmDeploys` when `peerDeploy` fails: warns and skips. Correct.

**Tests**
- `update_integration` `Start` closure: blocks on `<-started` with no ctx (F10).

## Findings

**F1. MEDIUM, design.** `lymnet/farmlisten/deploy.go:305-319`, with `lymnet/peerengine/login.go:109-124`.
A failed install can leave the farm server stopped, or with a mismatched lym and release. The listener does not start the server, check, or swap back. It also stops deploying to that peer for the rest of its life.
- The login ends the running server at `serverLockLines` (`login.go:109`) before it takes the install lock (`flock -w 60 8 || refuse`, `login.go:113`) and before the `mv` steps (`login.go:120-124`).
- A refusal or `set -e` exit after that point leaves the farm with no server. An exit between `mv … release` and `mv -f … lym` leaves a release directory that does not match the installed lym.
- `runDeploy` (`deploy.go:305-319`) only sets `link.unusable`, closes the conn and returns. There is no `Start`, no pending record, and no swap back.
- `unusable` is set for any `installOn` error, transient ones included: an SSH blip, the 60 s lock timeout, or a stage directory that a server start's leftover sweep removed. Every later release to that peer then goes over the link through the farm's own lym, the path the task removes.

**F2. MEDIUM, design.** `lymnet/farmlisten/deploy.go:320`, with `deploy.go:424-440`.
The pending record is written only after `installOn` returns.
- If the listener ends, or the process dies, while the login runs, the remote install can still finish. The ctx kill only ends the local `ssh`.
- That leaves the new release installed, never checked, with no `pending.json` for the next listener to take up.
- If that release starts but never connects, no Hello comes, so no check or swap back ever runs. This is the stranding the task removes.
- On ctx end, `installOn`'s error also sets `unusable`.

**F3. LOW, design.** `lymnet/farmlisten/deploy.go:405-406`.
`startAndCheck` treats any `Start` error as a failed check. A transient failure of `handFarmPairing` over SSH therefore records a good release in `failed.json` for good, and triggers a swap back. `Start` also runs before the check timer starts, so the start itself is not bounded by `CheckBound`.

**F4. LOW, design.** `lymnet/farmlisten/deploy.go:367-377`.
`checkDeploy` checks `deployCtx.Err()` only before `swapBack`. If the listener ends during the swap back's check, `startAndCheck` returns "the listener ended during the check". That reaches the orch as "the swap back to the kept release failed too … the operator runs that machine's peer setup script", even though the kept release was installed. No pending record is left for the swap back's check.

**F5. LOW, design.** `lymnet/farmlisten/deploy.go:361`, with `deploy.go:111-117` and `deploy.go:127-130`.
If `failed.json` cannot be written, `writeRecord` only warns. If it cannot be read, `readRecord` warns and `failedSerial` returns 0. Either way the rule against sending that release again is not enforced. The next Hello deploys the failed release again, and the deploy, fail and swap-back cycle repeats.

**F6. LOW, design.** `lymnet/farmlisten/deploy.go:432-438`.
The error from `WriteReleasePayload` (for example a missing kept plugin tar) reaches `cmd.Run` only as an exec stdin-copy error, which is dropped once the process exits non-zero. A local fault is then reported as the login's refusal ("the release payload is no tar …"), and it marks the peer unusable.

**F7. LOW, design.** `lymnet/farmlisten/deploy.go:296-302`.
In these cases `runDeploy` returns silently:
- `heldRelease` errors or reports nothing held;
- kept ≥ serial;
- failed ≥ serial.

`deployRelease` has already marked the connected farm down ("takes this machine's release … by a deploy over SSH"), and `report` returned true, so no Provision was sent. The farm then stays down for this hub, with a false cause, until it reconnects.

**F8. LOW, design.** `lymnet/farmlisten/update.go:209-211`.
The new lacking case matches whenever held ≤ failed. When another hub's release 41 failed and this hub holds 40, the cause reads "this machine's release 40 failed its check", which names the wrong release.

**F9. LOW, design.** `lymnet/farmlisten/deploy.go:289`, with `deploy.go:328`.
`runDeploy` and `resumeDeploy` take the deploy lock with `filelock.Acquire`, which blocks and ignores the ctx. `Run`'s `deploying.Wait` therefore holds the listener's shutdown until another hub's whole deploy ends: up to the 10 min install plus the check, twice.

**F10. LOW, design.** `internal/farmlive/update_integration_linux_test.go:452-458`.
The test's `Start` waits on `<-started` without watching ctx. If a `farmkit.OutcomeOf` before it fails the test, that `Start` never returns, and `Run`'s `deploying.Wait` hangs the listener's cleanup.

No throwaway repositories were created.

Tool calls:
1. `lymnet/internal/filelock/filelock.go` (`Acquire`, `TryAcquire`) and `lymnet/spawn/spawn.go` (`Run`): whether the lock blocks or honours a ctx, and how `installOn`'s process error surfaces. The manifest did not include either.
