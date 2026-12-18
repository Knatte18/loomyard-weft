---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/pairteardown/skip.go#driverChecksSkipped
    summary: The goal point that a run whose agent is idle at a question counts as quiet for fabric remove is not built; an unpaused run idle at a question still waits out the quiet bound and is refused.
    fix: "In internal/pairteardown/skip.go, make the quiet check of `fabric remove` (driverChecksSkipped, or the quiet wait it gates) read a pair whose agent is idle at a question as quiet. Use the same provider-specific pane reading that `lym tender pause` uses to report `already_idle`, reached through its existing package rather than a copy. Add a row for the idle-at-question reading to the existing quiet or skip test of pairteardown. Unverified: which package exports the pause's idle reading and whether pairteardown may import it under PATTERN-shuttle-provider-seam; the fixer must find it. If that reading cannot be reached from pairteardown, the gap stays open for the parent to rule."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/fabricengine/broadflows_test.go:454
    summary: No test drives the new discard in the removal's teardown job, though it archives and deletes a task branch on origin whether or not its work landed; RemovalJob's DiscardTask and FailedTeardownSteps' discard step have no row either.
    fix: "In internal/fabricengine/broadflows_test.go, inside TestRemove_ArchivesTheRecordsTipAndTearsThePairDown, add a subtest next to DiscardsAnUnlandedTaskBranchUnderAnArchiveTag. It calls h.Topology.RemoveDiscardingTaskBranch on a pair with an unlanded task branch pushed to origin. Under testing.Testing() the hold runs in process, so the discard has already run when the call returns. Assert the task branch is gone locally and on origin, and that the archive tag of its tip is on origin. In internal/fabriccore/removal_test.go TestRemoval, add a row asserting RemovalJob sets DiscardTask only when Remote and DiscardTask are both set, and only on the outer job, not on Then. In internal/fabriccore/teardownjob_test.go TestFailedTeardownSteps, add a row with TaskDiscardError set, expecting the step \"the discard of its task branch\" with the way forward naming job.Rerun."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/pairteardown/skip.go:178
    summary: The new awaitRunLockOrPass doc justifies passing a holder at once with a claim the code does not bear out; the wait could have seen the holder release the lock cleanly.
    fix: "In internal/pairteardown/skip.go, replace the line \"Such a holder is passed at once, with no wait, since the owned-process end reaches it whatever the wait would see.\" with \"Such a holder is passed at once, with no wait, and the owned-process end then ends it.\""
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/pairteardown/skip.go:74
    summary: The EndBeforeSessionDown doc still says a holder left by a pause or a network-gate wait passes the wait; it now passes at once, and only a holder that would be refused is waited for.
    fix: "In internal/pairteardown/skip.go, in the EndBeforeSessionDown doc comment, replace \"a holder that a pause or a network-gate wait leaves behind passes the wait.\" with \"a holder that a pause or a network-gate wait leaves behind passes at once, and any other holder is waited for, bounded.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/cancel.go:162
    summary: The cancelReport.ArchiveTags doc says it lists the tags that hold the deleted task branch tips, but a cancel whose removal handed off its remote steps now leaves it empty while the child archives the branch later.
    fix: "In internal/battencli/cancel.go, replace the ArchiveTags field comment with two lines: \"ArchiveTags lists the archive tags that hold the task branch tips the cancel deleted itself.\" and \"It is empty when the removal handed the discard to its background teardown child, which makes the tags after the cancel returns.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: internal/fabricengine/remove.go:89
    summary: The RemoveDiscardingTaskBranch doc comment is written in terms of another symbol (as Remove does), which scribe's self-contained comment rule forbids.
    fix: "In internal/fabricengine/remove.go, replace the line \"RemoveDiscardingTaskBranch removes the pair as Remove does with remote set.\" with \"RemoveDiscardingTaskBranch removes the slug's paired warp and weft worktrees, with their origin steps.\" and keep the comment's remaining lines."
---

### [BLOCKING] The idle-at-question half of the goal is not built

**Location:** `internal/pairteardown/skip.go#driverChecksSkipped`

**Issue:** The board entry's `## Idea` reads: "a paused run, or one whose agent is idle at a question, counts as quiet for `fabric remove`".
The diff builds the paused half (`awaitRunLockOrPass` passing a paused holder at once) but leaves `driverChecksSkipped` and the quiet wait untouched.
The change description says so itself: "An unpaused run whose agent sits idle at a question is not yet read as quiet. `fabric remove` still waits its quiet bound, then refuses with the way forward to pause the run."
The record has no `Added after Discussion` entry or ruling that drops this point, so the deferral is the writer's own.
The goal's "finish in seconds whatever row it stands at" therefore still fails for an unpaused run at a question.

### [MEDIUM] The teardown child's task-branch discard has no test

**Location:** `internal/fabricengine/broadflows_test.go:454`

**Issue:** `runRemoteTeardown` now runs `discardTaskBranchHeld` when `job.DiscardTask` is set (`internal/fabricengine/remoteteardown.go:85`).
That discard archives and deletes the slug's task branch on origin whether or not its work landed.
A break there either loses unlanded work or silently leaves the branch on origin, which the test-economy rule counts as critical.
A grep of every `_test.go` file finds `DiscardTask` only in `internal/battencli/cancel_test.go`, where a fake stands in for the removal.
No fabricengine flow calls `RemoveDiscardingTaskBranch`.
`TestRemoval` and `TestFailedTeardownSteps` have no row for `DiscardTask` or `TaskDiscardError`.
Per the test-economy rule this is MEDIUM at most.

### [LOW] awaitRunLockOrPass's rationale overstates what the end reaches

**Location:** `internal/pairteardown/skip.go:178`

**Issue:** The comment says a passing holder is passed at once "since the owned-process end reaches it whatever the wait would see".
The old bounded wait could see the holder finish and release the lock, which lets it exit cleanly rather than be ended mid-operation.
Passing a paused holder at once is what the goal asks for, so the behaviour is not the defect.
The stated reason is wrong, and it hides the trade a reader of `lym reed down`'s path needs to know about.

### [LOW] EndBeforeSessionDown's doc still describes the old wait

**Location:** `internal/pairteardown/skip.go:74`

**Issue:** The diff updated the same wording in the file header and in `doc.go`, but this doc comment still says the holder "passes the wait".
`EndBeforeSessionDown` calls the changed `awaitRunLockOrPass` through `awaitOrPass`, so `lym reed down` now passes such a holder at once.

### [LOW] cancelReport.ArchiveTags doc no longer covers the hand-off

**Location:** `internal/battencli/cancel.go:162`

**Issue:** `removePairAndBranch` returns before the discard when `result.RemoteHandedOff` is true (`cancel.go:878-880`), so `ArchiveTags` stays empty.
The field doc still says it lists the tags that hold the deleted task branch tips.
Readers of the `archive_tags` output cannot tell an empty list from a branch that was never there.

### [LOW] RemoveDiscardingTaskBranch's doc leans on Remove

**Location:** `internal/fabricengine/remove.go:89`

**Issue:** The doc comment opens "removes the pair as Remove does with remote set".
Scribe's code-quality rule requires a doc comment to be correct to a reader who knows no other named symbol, and it allows no "as X does" comparison.

## Rejected

- Merge danger `two-way` door against the new `discard_task` key of `TeardownJob`. The key is additive and `omitempty`, and only the same binary's teardown child reads it from stdin. The pending-teardown record that carries it is only listed or dropped (`SettleGonePairTeardown`), never re-run, by another binary. A revert leaves the key unread, and the cancel's re-run discards in process. The change stays reversible, so `two-way` holds.
- Code-correctness lens LOW design finding that passing a paused holder at once kills a step mid-operation on `lym reed down`. The goal asks that a paused run count as quiet, and the old code ended the same holder after `runLockWait` anyway. Kept only as the comment-accuracy finding F3.

## Focus departures

None. Verdicts on the focus questions:

- Paused and idle-at-question runs (`skip.go`, `teardown.go`, `removal.go`): a paused run now passes at once. An idle-at-question run that is not paused does not (F1). A genuinely active, unpaused driver still gets the quiet wait, and a holder that would be refused still gets the bounded run-lock wait.
- `batten cancel --remove`: it ends the run's processes before the removal, as at the base, and returns once the removal hands off. The child is detached (`proc.Detach`) and gets its whole job on stdin before the cancel returns, so the cancel exiting does not break the hand-off. `add.go` takes the same teardown lock, so a new pair of the slug waits for the discard.
- The teardown that no longer waits still finishes its work. The discard runs last, under the held lock, once the job's steps and their follow-up ran with no failure. A failed discard keeps the pending record, whose way forward is the cancel's re-run. Both `Root-Cause:` trailers name the wait that caused each hang, not a timeout, and the diff removes both waits.
- Tests: `awaitrunlock_integration_test.go`'s tightened assertion reaches the paused path and still checks what its name states. No test drives the child discard (F2).
- Comments and commit messages: F3–F6. The commit messages match the diff.
