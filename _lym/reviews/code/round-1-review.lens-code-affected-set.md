```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changed signatures, keys, outputs and behaviours force outside the lines they touch.

**Per change, the set found and whether it is covered:**

- **`pairRemover` gains `RemoveDiscardingTaskBranch`** (`internal/pairteardown/removal.go:19`).
  - Implementers are `*fabricengine.Topology` (`remove.go:93`) and the test fake `recordingRemover` (`removethrough_test.go:27`).
  - Both implement it. Covered.
- **`pairteardown.Request.DiscardTaskBranch`.**
  - The only production setter is `battencli.removePairAndBranch` (`cancel.go:870`); its reader is `removeThrough`.
  - Tests: `cancel_test.go:508` and the new row at `:792`; `removethrough_test.go`.
  - `doc.go:166` is updated. Covered.
- **`Topology.RemoveDiscardingTaskBranch` and `removePair`'s new parameter.**
  - Every `removePair` call in `remove.go` is updated. Covered.
- **`RemoveFacts.DiscardTask`, `TeardownJob.DiscardTask` (JSON `discard_task`) and `TeardownOutcome.TaskDiscardError`.**
  - Writer: `RemovalJob`. Readers: `runRemoteTeardown`, `teardownFailures`, `FailedTeardownSteps`.
  - The job also goes into the pending-teardown record and onto the child's stdin. The key is additive, so tolerant records are not violated.
  - The fabriccore tests (`removal_test.go`, `teardownjob_test.go`) have no row for the new key or the new failure step, and no fabricengine flow test runs a job with `DiscardTask`. That is a coverage question for the handler or another lens, noted and left there.
  - Docs are covered.
- **`remoteOutcome.failure()` now includes `taskDiscardErr`.**
  - Callers: `finishTeardownHold` (`runners.go:702`, as `RemoteErr`) and `RunTeardownChild` (choosing `weftRoot`, notice and record clearing).
  - The new error reaches both through the same function. Covered.
- **`discardTaskBranch` split into `discardUnderHold`.**
  - Callers are `DiscardTaskBranch` and `discardTaskBranchHeld`. Covered.
- **`awaitRunLockOrPass` passes a passing holder at once.**
  - Readers and descriptions:
    - `teardown.go:155`, the `awaitOrPass` field comment, which still says it "waits for the pair's run lock before the owned processes are ended". It is still roughly true, since it waits when the holder does not pass. Not flagged.
    - The `skip.go` file header and `doc.go:24-28`: updated.
    - The `EndBeforeSessionDown` doc (`skip.go`, the lines before `func (t *Teardown) EndBeforeSessionDown`): not updated. See F1.
    - `awaitrunlock_integration_test.go`: updated, and the assertion is tightened.
    - `CancelLockWait`/`cancel.go`: a different path (`awaitPairRunLock`), not affected.
- **`removePairAndBranch` returns early on `RemoteHandedOff`.**
  - Readers of the report: `cancelcmd.go:179` (`archive_tags` output), `cancelNotice`, and the `cancelReport.ArchiveTags` field doc (`cancel.go:162`).
  - The field doc is not updated. See F2.
  - The `cli.go` order doc is updated.
  - The stencil `orch-template-role.md:37-38` says `--remove` discards the pair, which is still true. Covered.
- **PATTERN:**
  - No declared PATTERN changes are rendered in the directive, so nothing is owed there.
  - `PATTERN-pair-remote` background line 6 ("a pair's remote steps hold the slug's teardown lock") still holds, because the discard runs under that lock.
  - `PATTERN-fabric-boundary`: the git work stays in `internal/fabricengine`.
  - `PATTERN-run-records` and `PATTERN-tolerant-records`: the new key has `omitempty`, and no unknown key is refused.
  - Covered.
- **Commit messages.**
  - Both commits carry a `Root-Cause:` trailer, and neither carries `Pattern-Departure:` or `Loosened-Check:`.
  - The messages match the diff. Covered.

**Findings:**

- **F1. LOW, consistency, `internal/pairteardown/skip.go`, the `EndBeforeSessionDown` doc comment.**
  - It still says "It then waits for the run lock and ends the registered processes; a holder that a pause or a network-gate wait leaves behind passes the wait."
  - Since `awaitRunLockOrPass` changed, such a holder passes at once, with no wait. Only a holder that would be refused is waited for.
  - The diff updated the same wording in the file header and `doc.go` but left this one.
  - Evidence: `skip.go` (the `EndBeforeSessionDown` doc, read in context) against `skip.go:175-198`.
- **F2. LOW, consistency, `internal/battencli/cancel.go:162`, the `cancelReport.ArchiveTags` field doc.**
  - It says "ArchiveTags lists the archive tags that hold the deleted task branch tips."
  - When the removal hands its remote steps off, the cancel now returns before any discard. `ArchiveTags` stays empty even though the branch will be archived and deleted later by the child.
  - The JSON output `archive_tags` (`cancelcmd.go:179`) therefore reads as "no tags" without saying why.
  - Evidence: `cancel.go:878-880` (the early return) and `cancel.go:162`. The summary's design decision says the same, but the field doc does not.

**Tool calls:**

1. A grep for `pairRemover` implementers and for docs describing the run-lock wait, plus a docs/pattern grep for the discard. The context lacked the interface's other implementers and the docs outside the diff.
2. A grep of the run-lock wording in `cancel.go`, `teardown.go`, `doc.go` and `loop.go`, and of the teardown-child and discard wording in the pair-remote and fabric-boundary backgrounds. The context lacked those descriptions.
3. A grep of the teardown child and discard in `fabricengine/doc.go` and `PATTERN-pair-remote.md`, and a read of the `RemoteHandedOff` doc in `verbresults.go`. The context lacked both docs.
4. A grep of the `ArchiveTags` readers in battencli and of the stencils naming `batten cancel --remove`. The context lacked the cancel report's output readers and the stencil wording.
5. A read of the `cancelReport` field docs (`cancel.go:155-166`) and the stencil's `batten cancel` lines. The context lacked the field doc text.

I created no throwaway repository.
