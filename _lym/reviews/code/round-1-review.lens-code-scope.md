```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the Goal point of the board entry that asks for it.

**Decisions.** The decision record has no plan and no `Added after Discussion` entries, so the decisions are the Goal's Aim and its three points:
- **G0 (Aim):** the batch wait waits only for a run that is about to arrive, and Finalize wait time shows in the run's records and in `lym report timing`.
- **G1:** the batch wait waits only for runs past their recipe's last review row.
- **G2:** each landing wait (batch, queue and parent lock) is recorded in the run's record as it ends.
- **G3:** the timing report ends a run's phase at its own Friction-Reflect record and counts a run whose shed state is done as finished, whether or not its worktree stands.

**Per change:**
- **C1** – `loomrecipe.LastReviewRow`, the `GatherRun.LastReviewRow` field, `readGatherRun` wiring and the `pastLastReview` filter in `runsDue` (`internal/loomrecipe/names.go`, `internal/landingshed/deps.go`, `internal/loomcli/landinggather.go`, `internal/landingshed/finalize_gather.go`). Traces to G1 and G0.
- **C2** – Wording of the batch-wait rule in `contracts/orchrole/role-landing-halts.md`, the darn, hardener, jacquard and sampler recipe comments, `docs/overview.md`, `internal/landingshed/doc.go`, the comments in `finalize.go` and `finalize_gather.go`, `template.yaml` `batch_wait_min`, and `pattern/PATTERN-landing.md`. Forced by C1: each of these describes the rule C1 changes.
- **C3** – Tests for C1: `TestLastReviewRow`, the `IgnoresRunAtLastReviewRowDueWithinWindow` row and the `LastReviewRow` fields in `TestGatherBatch`, and the `TestGatherRuns` expectation. Forced by C1.
- **C4** – The new `internal/landingwait` package (`Wait`, `Record`, `Append`, `Parse`, the three kinds), plus `Finalize.recordWait`, the deferred batch-wait record, and the stretches `parentGuard.onWaitEnd` reports with `lockWaitKind`. Traces to G2.
- **C5** – `landingwait` added to landingshed's import allowlist, the `RecordsDir` comment, the `doc.go` paragraph, the `docs/overview.md` tree line, and `pattern/PATTERN-sole-parsers.md`. Forced by C4. The commit's `Loosened-Check` trailer names the allowlist change.
- **C6** – Tests for C4: `TestAppend`, `TestParse`, `testmain_test.go`, the record assertions in `TestGatherBatch`, and the stretch subtest in `parentguard_test.go`. Forced by C4.
- **C7** – Report side of the waits: `readLandingWaits`, `RunRow.landingWaits`, the `WaitLandingBatch`, `WaitLockQueue` and `WaitParentLock` kinds in `timingWaitKinds`, the waits added in `runWaits`, the landed and pair-branch reads in `ComputeTiming` and `selectPairRuns`, and the `reportengine/doc.go` wait paragraph, with its test row and allowlist line. Traces to G0 ("shows … in `lym report timing`") and to G2 ("so `lym report timing` … can show them").
- **C8** – `RunStateFinished` and `RunRow.finished`, the `selectInFlight` → `selectPairRuns` rename, `readPairRecords`, the done-state classification (live pair or not), the `timeRun` state switch, the `doc.go`/`ComputeTiming` comments, and the test row for a done branch, live and not live. Traces to G3. The refactor into `readPairRecords` is forced: a non-live branch's status must now be read to learn whether it is done.
- **C9** – Commit `5bea8ffcc`, which only re-breaks wrapped comment lines. Forced by the comment lint on C1–C8.

**Per decision:**
- **G0:** C1, C7.
- **G1:** C1, plus C2 and C3.
- **G2:** C4, C7, plus C5 and C6.
- **G3:** C8.

No Added-after-Discussion entries exist to trace.

**On G2's "queue" wait:** the change records the queue wait as `lock_queue`, the stretch of the parent-lock wait during which another run's turn comes first. I looked for any other place Finalize waits between the batch wait and the lock. `parentPushBlocks` ends the call rather than waiting (`internal/landingshed/finalize.go:752-757`), and `actOnOutcome` holds no wait (`internal/landingshed/finalize_queue.go:90`). So there is no separate landing-queue wait the diff leaves unrecorded, and every part of G2 is built.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point has a change that builds it.

Tool calls:
1. grep of `finalize_queue.go`, `finalize_batch.go` and `finalize.go` for other waits: my context did not show whether Finalize has a landing-queue wait outside the batch wait and the parent-lock wait, which G2's "queue" wait needed settled.
