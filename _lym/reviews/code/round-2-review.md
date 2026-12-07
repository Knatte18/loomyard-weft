---
verdict: BLOCKING
findings:
  - id: F7
    severity: BLOCKING
    class: consistency
    location: internal/shuttleengine/gatewaits.go#HasGateWaits
    summary: Runner.HasGateWaits is a production function only tests call (the loom, Webster and card-fixer wiring tests), and the PATTERN-test-only-code guard's allowlist holds no entry for it.
    fix: "In cmd/lym/testonlycode_linux_test.go, append to testOnlyCodeAllowed the entry `{Key: \"internal/shuttleengine.Runner.HasGateWaits\", Why: \"reads the Runner's unexported gate-wait reader for the wiring tests of internal/loomcli, internal/webstercli and internal/gatecli\"}`; keep HasGateWaits where it is, since it reads unexported Runner state and tests of other packages call it, so neither export_test.go nor a kit can hold it. Unverified: that the guard's rta analysis leaves HasGateWaits unreached. No production interface declares the method and no non-test caller exists (grep of internal and cmd), but the guard carries `//lym:only upkeep` and could not be run here; an entry that matches no unreachable function fails the guard. The existing Runner.HasReplyProbe has the same shape and no entry either; it predates this range and is not part of this finding."
prior:
  - id: F1
    status: resolved
    answer: Each front that starts or joins a run writes its own record under the run's waits directory (detachfront.go run, detachspans.go recordCallWait), CallWaitsIn reads per-call records bounded by the call's own until, the --wait path is stated as a bound in the CallWaitsIn doc and the change description, and TestCallWaitsIn holds the joined-run and starter-not-extended rows.
  - id: F2
    status: resolved
    answer: newStrandRig calls runner.SetGateWaits(CallWaitsIn(location.AnchorPath())), and gatefixer's Await leaves out WaitedWithin, which unions usage-limit and gate-wait intervals through pauserecord.Excluded, so overlap counts once. The WaitReader capability reasoning holds, since every gatefixer.Deps site passes the runner or a starter holding it.
  - id: F3
    status: resolved
    answer: TestFrontRun_RecordsTheCallersWait drives front.run under a detachKeyDir key and reads the wait back through CallWaitsIn for the caller's strand; dropping the record, the strand or the end write fails it.
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: TestWire_EverySeamFilled, TestWire_ModeHubSelectsHubMode and TestNewStrandRig_RunnerIsWired each assert HasGateWaits on their runner.
---

### [BLOCKING] HasGateWaits is test-only code without an allowlist entry

**Location:** `internal/shuttleengine/gatewaits.go#HasGateWaits`

**Issue:** `PATTERN-test-only-code` bars a function only tests call from a production file,
except a reference that reads its package's own state for other packages' tests, which "takes an entry in the guard's allowlist naming the tests that use it".
`HasGateWaits`, added in ae331e89b for F6, is called only from `internal/loomcli/wiring_seams_test.go`, `internal/webstercli/wiring_test.go` and `internal/gatecli/strandrig_test.go`.
`testOnlyCodeAllowed` in `cmd/lym/testonlycode_linux_test.go` has no entry for it, so the upkeep run of the guard reports it.

## Observations below the incremental bar

This round is incremental, so these are not raised as findings; they are recorded for the parent to weigh.

- `waitSpan` in `internal/gatecli/detachspans.go` skips any record whose mtime is not after `from`, with the comment "A record last written before the window is a call that ended before it".
  That holds for a returned call but not for one still waiting: its record was last written at its start.
  A shuttle run's `from` is its `createdAt`, and `reconstruct` in `internal/shuttleengine/attach.go` sets `createdAt` to the attach time.
  A run re-attached while its session is inside a capped gate call therefore never sees that call, and the rest of the call, up to its long cap, counts against the fresh deadline.
  `TestCallWaitsIn` has no row for a call that began before the window and is still waiting.
  Severity on its own would be MEDIUM.
- `internal/gatecli/doc.go` and the change description say a wait with no end runs until "the call's deadline", while `front.run` records `until` as `f.deadline.Add(f.seams.grace)`, two minutes later in production.
  A killed call over-counts by the grace. LOW.
- A call that ends inside `startOrJoin`, such as one that waited on the key lock and answered `starting`, or a failed start after the claim wait, records no wait, though its time ran from `f.start`.
  Bounded by the lock margin and claim bound in practice. LOW.

## Focus answers

- Per-caller records: a call that starts or joins a run counts for its own strand alone; `--wait` is an explicit bound.
  A call that never returns ends at its deadline plus grace (see the observations).
  A failed first write leaves the wait uncounted, a failed end write leaves it counted until `until`, both logged, and the doc comment of `recordCallWait` says so.
- Fixer sessions: the card fixer's runner deadline and `gatefixer.Await` both leave out the fixer's gate waits.
  Both union them with usage-limit intervals through `pauserecord.Excluded`, so overlap counts once.
- Wiring tests: `TestFrontRun_RecordsTheCallersWait` fails if the front stops recording the caller's strand under the directory `CallWaitsIn` reads, since both go through `detachKeyDir`.
  The three wiring tests fail if their runner loses `SetGateWaits`.
- Change description: its exclusion claims, bounds and `one-way` / `shuttle` Merge danger match the diff, apart from the deadline-versus-grace wording noted above.
