---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/landingshed/finalize_batch.go:366
    summary: "The goal's rule that a rule whose corners need tests moves into a pure function or table tested at tier 0 is still not built: judgeMember keeps its ordered leave-out checks interleaved with seam reads, the only tests of its causes are the loomcli tier 1 batch flow, and the change description still defers the move. The parent ruled this in scope."
    fix: "In internal/landingshed (package landingshed), split judgeMember in finalize_batch.go into a read step and a pure decision. The read step gathers, from the member's seams in today's order, a snapshot struct: holds a fixer change, the reconcile report's entry states and whether the member's code branch is BranchFastForward, ParentOwner's Here, the land-blocker count, OwnedElsewhere (when not PushSkipped), needsGitHubOnDisk, and the pull-request inputs resolveWithParentRule takes (mode, origin, hasCommits, record found, beam kind). The pure function takes that snapshot and returns whether the member may land, keeping today's precedence: any EntryEnded, EntryStopped or EntryOwnedElsewhere entry, or an unreachable report, leaves it out before the parent-owner check. Keep resolveWithParentRule's call where it reads config, or pass its decision (Open, Halt) into the snapshot. Add a tier 0 table test, tiergate.Require(t, 0), in a new internal/landingshed/finalize_batch_test.go with one row per leave-out cause plus one row that lands. Keep TestFinalizeQueue_LeavesOutAMember's one batch as the flow test. Then drop the deferral bullet from _lym/landing/summary.md's Design decisions. Unverified: whether resolveWithParentRule does I/O beyond its arguments (not read), which decides whether its decision or its inputs belong in the snapshot."
prior:
  - id: F1
    status: resolved
    answer: runsHubRegistrations is a package-level map built by an immediately called function from runsHubStartStates; no mutex or lazy construction is left, and runsHubRegistration only looks up the key and fails naming the list. Every start state of a newRunsFixture or newQueueHub call in internal/loomcli is in the list.
  - id: F2
    status: resolved
    answer: ThreeRunsLandWithOneGateRunOverTheDetachedChainCommitAndEachRecordsItsOwn now lands member three in its own call and asserts its recorded and landed lists equal HEAD's commit and its index row names it.
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: The opening now says every scenario is still checked except the one listed under Behaviours no longer reached, and that section holds one bullet.
---

### [MEDIUM] Batch member judging rules still have no pure core tested at tier 0

**Location:** `internal/landingshed/finalize_batch.go:366`

**Issue:** Carries round 1's F3, which the parent ruled in scope.
The goal asks that a rule whose corners need tests move into a pure function or table, tested by rows at tier 0.
`judgeMember` still reads each seam and decides in one body,
and the diff touches no file under `internal/landingshed`.
The leave-out causes are tested only through `TestFinalizeQueue_LeavesOutAMember`'s tier 1 batch,
and `_lym/landing/summary.md` still defers the move under Design decisions.

## Focus verdicts

- `runshub_helper_test.go` registrations: not a defect.
  `runsHubRegistrations` is a package-level `map[runsHubKey]*hubforge.Registration` filled at package initialisation from `runsHubStartStates`, with no mutex or lazy construction.
  I grepped every `newRunsFixture` and `newQueueHub` call in `internal/loomcli`.
  The worked start states are `{one}`, `{one,two}`, `{one,two,three}`, `{one,two,three,four}`, `{one,three}`, `{one,paused,moved,decided,five,six}` and `{one,three}+leftOutMemberSlugs`.
  The unworked ones are `{one}`, `{one,two}`, `{one,other}` and `{one,two,three}`.
  All of them are listed.
  `newQueueHub(t)` with no slugs takes `newParentFixture`, which needs no template.
  Each Build captures only its own start state's slugs and flag, and the board entries are written per copy, so the Build reaches no Bolt replay.
  Pushing pair branches from a Build matches `hubforge`'s own `template_test.go`.
- `TestFinalizeQueue_LandsABatch` tip member: resolved.
  `third` is read with `first` and `second` before any member call.
  Member three then lands in its own call, its recorded and landed lists are asserted equal to `[third]`, and `requireRow("three", wantRow("three", third))` checks its index row.
- `_lym/landing/summary.md` opening claim: consistent.
  It names one exception, and Behaviours no longer reached lists one bullet.

## Rejected

- The after timings were taken on `bc05678a4`, and the fix commits since add one Finalize call to one subtest.
  This is not BLOCKING and not on a fix hunk's own defect, so an incremental round raises no finding for it.
- The summary's "built once per test binary for each slug list" leaves out the worked flag in the template key.
  It is below BLOCKING, so not raised in an incremental round.
