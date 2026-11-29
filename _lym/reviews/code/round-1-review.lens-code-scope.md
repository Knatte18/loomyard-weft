```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry and listed any goal point no change builds.

**Decisions (goal points of the amended entry; the record has no `Added after Discussion` entries)**
- G1: a tier-2 test that uses the loomcli tmux smoke fixtures and the providerless shuttle config. Built by C1.
- G2: the tapestry case runs `goto --to Discussion-Write` and then `resume`, and asserts the status file shows Discussion-Write running. Built by C1 (`Tapestry` row).
- G3: the jacquard case, re-seeded as tapestry, runs `goto`, `start` where needed and `resume`, with the same assertion. Built by C1 (`ReseededJacquard` row).
- G4: the entry's gap statement says no test reaches the Stuck reason's batten-pair case. No change builds it, and `_lym/landing/summary.md` leaves it out explicitly (see F1).
- G5: first check that the providerless config lets Discussion-Write start without an LLM. This is a check made before coding, not a code change. The summary's first design decision records it, and the passing tier-2 run bears it out.

**Changes**
- C1: new `internal/loomcli/smoke_recordseedresume_test.go`, with `holdDiscussionWriteRunning`, `reseedAsTapestry`, `TestRecordSeedStuck_ResumeRunsDiscussion` and `discussionRowPatience`. Traces to G1, G2 and G3.
- C2: `seedGoRun`, `plantStuckAtRecordSeed` and `runLymVerb` move from `jacquardrecord_integration_test.go` to `smoke_helpers_test.go`, and `jacquardVerbTimeout` is renamed `lymVerbTimeout`. Forced by C1: both files now call these helpers, and `smoke_helpers_test.go` is the home its header names for helpers shared across tiers.
- C3: `readRunStatus` moves to `smoke_helpers_test.go`, along with the header's new mention of the Stuck-plant helper. The `readRunStatus` half traces to no goal point and is not forced (see F2). The header line is forced by C2.

**Findings**

- F1 — LOW, class `scope`, location `internal/loomcli/smoke_recordseedresume_test.go:231`. The entry's Goal names the batten-pair case of the Stuck reason as a gap ("none reaches the Stuck reason's batten-pair case"), and the diff does not cover it.
  - Evidence: `_lym/discussion/decision-record.md:6` names the gap. `internal/loomshed/recordseed.go:86-95` shows that this way forward is `lym batten cancel … --remove`, `board upsert`, `set-status`, `lym batten run`, with no goto or resume.
  - The entry's `Idea` (record lines 8–11) frames "each case" as following goto, start and resume. Read that way, the batten-pair case is outside the asked test, and the summary's "Design decisions" says it is left out.
  - The entry is ambiguous and the deviation is not recorded, so I file this as LOW scope for the handler to rule on. If the handler reads the entry as asking for the batten-pair case too, it becomes a missing goal point.
- F2 — LOW, class `scope`, location `internal/loomcli/smoke_helpers_test.go:159`. The diff moves `readRunStatus` into the shared smoke helper file, but no tier-2 file calls it. Its only caller is `internal/loomcli/jacquardrecord_integration_test.go:188`.
  - The move traces to no goal point and no traced change forces it.
  - It also falsifies the claim in `_lym/landing/summary.md` and in commit 087b7073e that the moved helpers go to the shared file "since files of both tiers now use them". That claim does not hold for `readRunStatus`.

Tool calls:
1. `grep` for the callers of `readRunStatus` across `internal/loomcli/*_test.go`, because the manifest did not show whether the new tier-2 file or any other file calls the moved helper.
