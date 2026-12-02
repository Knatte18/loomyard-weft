```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would fail if it broke, and flag narrow tests that should be merged.

**Per critical behaviour, the test that pins it:**
1. Another caller is refused while the arbiter holds a Code-Review stop, and the refusal names the attempt and deadline. Pinned by `TestCirclingVerb_Refusals` rows "continue from another caller while the arbiter holds the stop" and "accept from another caller…" (internal/loomcli/circling_test.go:190-199).
2. The arbiter is refused once its hold has ended. Pinned by `TestCirclingVerb_Refusals` row "continue from the arbiter once its hold ended" (circling_test.go:200-204).
3. A refusal records nothing. Pinned by the refusal loop's `len(f.records) != 0 || len(f.accepted) != 0` check, which covers every new row.
4. The arbiter, while it holds the stop, can still rule a finding in scope, so its existing in-scope recording keeps working. Pinned by `TestCirclingVerb_Records` row "the arbiter ruling in scope while it holds the stop" (circling_test.go:182).
5. An unreadable marker refuses with a retry. Pinned by the row "arbiter marker unreadable" (circling_test.go:205).
6. A marker left past its deadline releases the hold, so a crashed arbiter never locks the parent out for good. **None.** The deadline comparison lives only in `preRun`'s `arbiterHold` closure (circling.go:381-387, `time.Now().Before(marker.Deadline)`). The fake hands `held` back directly, so no test reaches the comparison.
7. While a gate entry runs, the writer's idle probe reads busy and `Send` refuses with `ErrSessionBusy` and types nothing. Pinned by `TestGate_HoldsWriterInputWhileEntryRuns` (gate_test.go:1066-1101).
8. The gate hold is released after the entry. Pinned by the same test's stat of `gateHoldFileName` for the pass path. On the fail and error paths `endGateHold` runs unconditionally right after `closure()` returns (wait.go:1935), before any branch on the result, so the pass-path assertion covers them structurally.
9. A gate hold whose process has died holds nothing, and `Wait` removes a leftover file on entry, so a crashed gate never keeps the writer's mail queued for good. **None.** `gateHolds`'s `isAlive` branch (gatehold.go:115-122) and `Wait`'s `endGateHold` call on entry (wait.go:304) are reached by no test.

**Narrow-test redundancy:** none. The diff adds table rows to existing broad tests, and one new gate test whose behaviour no existing test covers. The accept and continue rows run the same `settlerRefusal` branch, but the accept row pins the stated design choice that accept is guarded too, and as a table row it costs no extra test.

**Findings:**
- **MEDIUM · design · internal/loomcli/circling.go:381-387.** No test catches a break in the deadline expiry of the arbiter hold. If the `time.Now().Before(marker.Deadline)` check is dropped or inverted, a marker left by a crashed arbiter refuses every parent call at the stop for good. That stalls the run, and the summary names preventing it as a design decision. Evidence: circling_test.go:163-165, where the fake returns `f.arbiterHeld` regardless of `Deadline`. Fix: put the held/deadline decision where the table test reaches it. For example, give `arbiterHold` an injected clock, or make `settlerRefusal` take the marker and a found flag and compare against an injected now. Then add one row with a marker past its deadline, where another caller is admitted.
- **LOW · design · internal/shuttleengine/gatehold.go:115-122 and wait.go:304.** No test catches a break in the stale-hold release. A hold file naming a dead process, or one left behind by a crash before `endGateHold`, would keep the writer's session busy and its creel mail queued indefinitely. Evidence: gate_test.go:1066-1101 covers only a live hold that its own entry removes. Fix: in `TestGate_HoldsWriterInputWhileEntryRuns`, plant a gate-hold file with a dead pid before the entry runs, and assert that `SessionIdle` does not report `gateHoldReason`. The package's `isAlive` seam (waitmark.go:33) already allows a stand-in.

Tool calls:
1. Read the `TestCirclingVerb_Refusals` loop body and grepped `arbiterStrand` in the test files. My context lacked the refusal loop's assertion that nothing is recorded, and whether `runArbiterStrand` has its own test.

No throwaway repositories were created.
