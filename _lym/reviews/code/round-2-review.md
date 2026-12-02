---
verdict: APPROVED
findings:
  - id: F1
    carries: F13
    severity: LOW
    class: decision
    location: internal/farmserve/update.go#swap
    summary: The one-update-per-10-minutes bound counts only a successful swap; a probe that fails records no time, so a caller whose successive builds each fail the probe holds every caller's new grants once per build, with no spacing.
    fix: "Choose one. Accept that a failed probe does not count toward the bound, and say so in internal/farmserve/doc.go's Update section, beside the line on DefaultUpdateEvery. Or count every probed update: in `swap` in internal/farmserve/update.go, record the time before `u.probe` runs, in `Swapped` or in a new `updateRecord` field that `updateRefusal` also reads, and add a `TestUpdateRefusal` row for another build asked for within the bound of a refused one."
prior:
  - id: F1
    status: resolved
    answer: "`serveHeld` calls `reapReplacedImageChildren`, which calls `proc.ReapInheritedChildren`, when `opts.Swapped` is set, before `opts.Probe` runs. Nothing on the path from `main` through `serve` and `Run` to that call starts a child. Both the swap's restart and the rollback's restart go through `restartAs`, which adds `-swapped`, so each new image reaps first."
  - id: F2
    status: resolved
    answer: "`provision` now waits in `enterProvision` on `swapReleased` until `releaseProvisions` closes it, which `await` does after a failed probe, so the provision is met. When its ctx ends first, it closes the stream and removes `staging` before it returns. Its later returns reach `storeGo`, which removes `staging` in a defer, or come after the stream is consumed."
  - id: F3
    status: resolved
    answer: "`swap` puts the binary at `InstallDir/selfexec.FarmBinaryName` and renames its own binary to the previous path only when it is not that path already. A server running as `lymfarm.previous` therefore leaves the new build at `lymfarm` once `connected` removes the previous path. `TestUpdate/AServerStartedAsThePreviousBinary…` covers it."
  - id: F4
    status: resolved
    answer: "`forgetRefusedUpdate` and its calls in serve.go and handoff.go are gone. The refusals of the machine probe, the handshake-version probe and `restorePrevious` now name `refusedWayForward`, and doc.go says the refusal lasts until the caller's build changes."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: open
    answer: Held by the parent, and the record has no added entry since the previous round that settles it, so it is carried.
  - id: F14
    status: resolved
---

### [LOW] A failed probe does not count toward the update bound (carried F13)

**Location:** `internal/farmserve/update.go#swap`

**Issue:** `swap` writes `Swapped` only after a successful rename, and `updateRefusal` reads only `Swapped`.
A probe that fails records the refused build but no time, so each new failing build is probed at once.
Before the probe it waits for every active run to end, holding every caller's new grants meanwhile.
The parent holds this finding, and no added entry settles it.

## Focus verdicts

- `serveHeld` and restart_linux.go: both re-execs pass `-swapped`, and the swapped image reaps before its first spawn. No defect.
- `provision`, `holdProvisions`, `releaseProvisions` and `finishProvision`: a provision that arrives during the hold waits.
  After a failed probe it is met, so its caller is not left down.
  Every early return removes `staging`, either directly or through `storeGo`'s defer. No defect.
- `swap`, `connected` and `restorePrevious` with the start script: a server running as `lymfarm.previous` leaves `lymfarm` holding the new build.
  If the new build's start probes fail, `restorePrevious` renames the previous binary onto `lymfarm`. No defect.
- Refused builds: no start or handoff lifts one any more. One path remains, listed under Rejected because it falls below this round's bar.
- Tests: `receive`, `add`, `begin` and the provisions hold each have their main branches driven, and the expected values come from literals or independent hashes.
  The gaps are listed under Rejected.
  `lym gate test ./internal/farmserve ./internal/farmlisten` passed at tier0.

## Rejected

These are defects that fall below this incremental round's rule, which raises only BLOCKING findings on changed hunks.
The parent may file them as board notes.

- The update record keeps one refused build.
  `swap` and `restorePrevious` overwrite `Refused` and `Cause`, so when a second caller's build is refused, the first refused build is lifted.
  When its caller connects again, the farm probes that build again, and it holds every caller's new grants until the active runs end.
  D7 keeps a refusal until the caller's build changes. This is MEDIUM at most.
- Several refusals in update.go name "start the farm again from its shortcut" as the way forward: `begin`'s `CreateTemp` failure, and `swap`'s two rename failures.
  A start that finds a server running hands it the pairing, and `dialer.replace` in dial.go keeps the held connection.
  So the caller stays refused on that connection, and nothing makes it send the update again.
  These failures are rare filesystem errors. This is MEDIUM at most.
- No test drives `updater.leave`, which gives up an update whose connection ended before the binary arrived whole.
  No test drives `receive`'s decode-error branch either. This is LOW.
