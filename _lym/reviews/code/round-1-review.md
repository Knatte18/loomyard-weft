---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/landingshed/finalize.go:608
    origin: lens:code-correctness
    summary: "A batch lands a fixer change that was never let through: neither the leader's batch path nor a member's judgement reads the fixer attempt record, so a change over the caps, rejected or awaiting the operator's acceptance, reaches the parent."
    fix: "Keep a run with a fixer change in its current row entry out of every batch. In landUnderLock step 1d, read fz.readAttempts(FixerAttemptsPath(fz.deps.RecordsDir, finalizeName)) and take no batch when rec.Baseline is non-empty or the returned reason is non-empty, so the run goes on to mergeAndGate, whose gateAndFix judges the change. In judgeMember (finalize_batch.go), make the same read over the member's seams, (&Finalize{deps: member.deps}).readAttempts(FixerAttemptsPath(member.deps.RecordsDir, finalizeName)), and leave the member out on either answer or on an error; landingDeps fills RowEntry, which that read uses. Add rows in internal/loomcli/finalize_queue_integration_test.go for a leader and a member, each with a record written by landingshed.WriteFixerAttempts whose change is over the caps and not accepted."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/loomcli/finalize_queue_integration_test.go:1077
    origin: lens:code-scope
    summary: "New rows hand-write seams that other modules answer in production (PullRequest.Mode, LandBlockers, ParentOwner), which PATTERN-test-stand-ins forbids and the added entry on plan F21 rules out."
    fix: "At the three PullRequest.Mode closures (near lines 1077, 1314 and 1332) set beam.pull_request through configengine.Set, as the setMode closure of TestFinalizeQueue_EntryAndOutcome does; move it to a queueHub method so every test uses it. ARunWithNoQueueEntryTakesNoMember needs a mode that changes between reads: wrap the production Mode seam in a closure that counts calls, rewrites the setting through configengine.Set and passes each call on. In AMemberWhoseParentAnotherMachineOwns provoke the answer through board state that the production parentOwner seam reads, written by boardengine's own writers. In AMemberWithALandBlocker make the member a run whose production LandBlockers lists a real blocker; landingDeps fills that seam only for a pawl run. Unverified: that queueHub can build either state (I did not read parentFixture's owner and pawl helpers). If it cannot, the row moves to where it can or the gap goes to the run's parent."
  - id: F3
    severity: MEDIUM
    class: design
    location: internal/landingshed/finalize.go:1349
    origin: lens:code-correctness
    summary: "A run whose own gate failed keeps no queue outcome while its fixer or fix review works with the lock freed, so another leader can batch it and even land its old head under the running session; D8 says a run on its own path is never batched with an unfixed head."
    fix: "Before runFixer and judgeFixerChange free the parent lock (finalize.go:1349 and 1436), give the run's entry the failed outcome when fz.deps.Queue is set and Queue.Read finds an entry: Queue.SetOutcome(fz.deps.Slug, landingqueue.OutcomeFailed, <task head from fz.deps.TaskHead>). Read first, since SetOutcome errors on an absent entry. Join keeps failed across the rejoin, so the run then gates and lands alone. Add a loomcli row where another run leads while a solo run's fixer works and does not take it."
  - id: F4
    severity: MEDIUM
    class: design
    location: internal/landingqueue/queue.go#Store.Backstop
    origin: handler
    summary: "The backstop marks a member's entry landed whatever task head the entry now names; an entry rejoined with new commits after the leader died is then taken as held, and the run ends Done with that work unlanded, against D8."
    fix: "Add TaskHead (json task_head) to MarkMember, fill it from member.entry.TaskHead in landPrefix, and in Store.Backstop call SetOutcome only when the standing entry's TaskHead equals the mark member's TaskHead; still write the ledger landing either way. A rejoin runs before the locked backstop (joinQueue precedes landUnderLock) and Join stores the new head with no outcome, so actOnOutcome's landed case cannot catch it. Add a TestStore_Backstop row: an entry rejoined with another head gets its ledger landing and keeps no outcome."
  - id: F5
    severity: MEDIUM
    class: consistency
    location: contracts/orchrole/role-landing-halts.md:6
    origin: lens:code-affected-set
    summary: The orch's landing-halts role file still says Finalize gates with no lock held and merges and gates again after lost races, both of which the diff removes.
    fix: "Rewrite the sentence that opens at line 6 and the one about a main that moves before the lock is taken: Finalize merges the parent with no lock and no gate, waits in the parent lock's queue, and the lock's holder gates and lands up to landing.batch_max queued runs together; a failed batch is bisected and the culprit gates and fixes alone."
  - id: F6
    severity: MEDIUM
    class: design
    location: internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_LandsABatch
    origin: lens:code-tests
    summary: "Batch membership and outcome routing are untested: a chain-conflicted or chain-held member, a chain shorter than two, a conflict run leading no batch, a merge-in task's TrueMerge, the member resolver's decision and a failed judging read."
    fix: "Add rows to the existing queue tables: two runs whose work conflicts (the member gets outcome conflict); a member whose work the chain already holds (left out, no outcome); a conflict-outcome leader with a waiting member that stays unlanded; a beam.pull_request merge-in run whose entry has TrueMerge true and lands with two parents; a member the resolver, not needsGitHubOnDisk, sends through a pull request; a member whose judging read fails (made unreadable, not stubbed) and is left out."
  - id: F7
    severity: MEDIUM
    class: design
    location: internal/loomcli/finalize_queue_integration_test.go
    origin: lens:code-tests
    summary: "Safety stops have no test: a failed restore after the batch gate, the leader's owner checks and lock re-read before the move, a needed conflict session of a failed or conflict run under the lock, and the front-of-queue retake within one Call, whose only test the diff deletes."
    fix: "Add rows: a batch gate that leaves a file the restore refuses ends Stuck naming it and lym loom resume with the marker kept; a parent lock released during the batch gate, and an owner changed during it, move nothing; a failed-outcome run whose merge under the lock needs a session frees the lock first; a run that frees the lock and retakes it in the same Call queues at the front, observed in the real parentlock store's waiter ticket."
  - id: F8
    severity: LOW
    class: design
    location: internal/loomcli/finalize_queue_integration_test.go
    origin: lens:code-tests
    summary: "Further behaviours have no row: RecordsToHold's picked commit in the mark, a pruned or unset upstream in the marked read and both backstop fills, the pushes-skipped backstop in loomcli, NewestLandingOf's first-parent limit, a culprit leader whose fix lands or whose attempts are spent, and an unjudged result mid-bisection."
    fix: "Add each as a row or assertion in the existing table that covers its behaviour: TestFinalizeQueue_LandsABatch, TestFinalizeQueue_BisectsAFailedBatch, TestFinalizeQueue_EntryAndOutcome, TestRunCommitsAhead, TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes and TestNewestLandingOf."
  - id: F9
    severity: LOW
    class: design
    location: internal/fabricengine/originreconcile.go:469
    origin: lens:code-affected-set
    summary: "originTargets skips a detached worktree entry, so while a leader's batch gate has its worktree detached, another process's origin reconcile judges neither of that pair's branches; D5 says the owner checks resolve the task branch ref."
    fix: "In originTargets, for a code entry that is detached and has a detach marker (ReadDetachMarker over its location), judge it by the marker's branch and add its slug to pairs, and make the reconcile move no code branch of that worktree: ffWorktree acts on HEAD. Unverified: which verdicts depend on pairs alone, and every move path that would need the skip; read judgeAgainstOrigin and originreconcilemoves.go before editing."
  - id: F10
    severity: LOW
    class: design
    location: internal/loomcli/landingdeps.go#landingDeps
    origin: handler
    summary: "A mark left by a leader that died before the move names unreferenced chain commits; once git's housekeeping prunes them, ParentHolds errors, the mark is kept, and every later taker of the parent lock fails."
    fix: "In both ParentHolds fills (loomcli landingDeps and fabriccli queueBackstop), when IsAncestor returns an error and the repository does not hold the commit, answer false with no error, so the mark is removed as for an unmoved parent. Fabric.CommitExists and gitrepo's SHAExists report that; call them only after the error, since they also answer false on a read error. Add a TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes row with a mark naming a commit the repository lacks."
  - id: F11
    severity: LOW
    class: consistency
    location: pattern/PATTERN-gate-slot.md:129
    origin: lens:code-affected-set
    summary: "The gate-slot background and Finalize.Call's doc comment say a Finalize gate's passing rerun is recorded as flaky and listed in the landing commit, and a failed call writes the failure record; the batch gate does neither."
    fix: "State in the background's two sentences that a batch's chain gate only logs a rerun-passed failure and writes no failure record, a culprit leader writing its record from the prefix gate's result; narrow the flaky sentence of Finalize.Call's doc comment (finalize.go:255) to a run's own gate."
  - id: F12
    severity: LOW
    class: consistency
    location: pattern/PATTERN-lym-files.md:23
    origin: lens:code-affected-set
    summary: The list of never-tracked caches under .lym names neither the landing queue nor the detach marker the diff adds.
    fix: Add the landing queue (entries and move mark) and the detach marker to the sentence that opens "Everything else run-related under `.lym` is a cache".
  - id: F13
    severity: LOW
    class: consistency
    location: docs/overview.md:344
    origin: lens:code-affected-set
    summary: The overview's internal package tree has no line for the new internal/landingqueue.
    fix: "Add a line for internal/landingqueue/ beside internal/landingshed/ in the tree: the landing queue of one parent branch, its entries, outcomes and move mark."
  - id: F14
    severity: NIT
    class: consistency
    location: internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_LandsABatch
    origin: lens:code-scope
    summary: The test's description names only the conflicting row's shuttle as the session stand-in, but AFailedBatchGateLeavesTheWorktreeOnItsUnmovedBranch also runs a fixer turn on spentFixerSeats.
    fix: Name spentFixerSeats and that row in the stated PATTERN-test-stand-ins exception of the doc comment.
---

### [BLOCKING] A batch lands a fixer change that was never let through

**Location:** `internal/landingshed/finalize.go:608`
**Issue:** The fixer caps, the fix review and the operator's acceptance are enforced only by `gateAndFix` and `judgeFixerChange`.
Step 1d calls `leadBatch` before either, and `takeBatch` and `judgeMember` never read the attempt record.
A solo gate failure sets no queue outcome, so a run halted at the fix review round cap and resumed without acceptance can lead or join a batch.
`landPrefix` then moves the parent over the rejected change, and `pushParent` removes the record.

### [BLOCKING] Queue rows hand-write seams of other modules

**Location:** `internal/loomcli/finalize_queue_integration_test.go:1077`, and near lines 1198, 1205, 1314 and 1332
**Issue:** `PullRequest.Mode`, `LandBlockers` and `ParentOwner` are replaced by closures with made-up answers.
`PATTERN-test-stand-ins` forbids a function in a seam field that stands in for another module, and the session-fake exceptions in the added entries cover none of these.

### [MEDIUM] A run is batchable while its own fixer works

**Location:** `internal/landingshed/finalize.go:1349`
**Issue:** `runFixer` frees the lock and sets no outcome.
Until the fixer commits, the run's owner is live and its task head still equals its entry's, so another leader takes it.
A pass on an intermittent failure lands the old head while the fixer session edits that branch.

### [MEDIUM] The backstop gives a rejoined entry the landed outcome

**Location:** `internal/landingqueue/queue.go#Store.Backstop`
**Issue:** The sequence is: the leader moves the parent and dies before the ledger writes; a member's driver restarts with a new commit; its `joinQueue` stores the new head with no outcome; its locked backstop sets `landed` with the old landing commit.
`actOnOutcome` sees that commit on the parent and takes the held path.
The run ends Done and removes its entry, and the new commit is not on the parent.
The window is narrow: it needs a leader death and a new member commit before any backstop runs.

### [MEDIUM] The orch's landing-halts file describes the removed flow

**Location:** `contracts/orchrole/role-landing-halts.md:6`
**Issue:** An orch reading it at a halt is told that Finalize gates with no lock and re-gates after lost races.

### [MEDIUM] Batch membership and outcome routing are untested

**Location:** `internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_LandsABatch`
**Issue:** Dropping the conflict outcome write, the held-link exclusion, the `merge-in` clause of `TrueMerge`, the `conflict` case's own return or the member resolver check fails no test.

### [MEDIUM] Batch safety stops are untested

**Location:** `internal/loomcli/finalize_queue_integration_test.go`
**Issue:** Removing the leader's owner checks or lock re-read before the move, the in-loop needed-session check or the `front = true` retake fails no test, and no row reaches the failed-restore stop.

### [LOW] Further uncovered behaviours

**Location:** `internal/loomcli/finalize_queue_integration_test.go`
**Issue:** The behaviours listed in the finding's summary have no row that fails when they break.

### [LOW] A detached leader drops out of other processes' origin reconcile

**Location:** `internal/fabricengine/originreconcile.go:469`
**Issue:** The target loop continues past a detached entry before it appends the pair, and does not consult the detach marker.

### [LOW] A pruned chain commit blocks every lock taker

**Location:** `internal/loomcli/landingdeps.go#landingDeps`
**Issue:** `merge-base --is-ancestor` on a missing object exits non-zero other than 1, which `IsAncestor` returns as an error, and `Backstop` keeps the mark on any error.
The chain commits of a mover that died before the move are unreferenced, and the hub's housekeeping prunes unreferenced loose objects older than a day.

### [LOW] Flaky and failure record wording ignores the batch gate

**Location:** `pattern/PATTERN-gate-slot.md:129`
**Issue:** The background states for every Finalize gate what holds only for a run's own gate.

### [LOW] The cache list misses the two new files

**Location:** `pattern/PATTERN-lym-files.md:23`
**Issue:** The background enumerates the caches under `.lym`, and the landing queue and detach marker are absent.

### [LOW] The package tree misses `internal/landingqueue`

**Location:** `docs/overview.md:344`
**Issue:** The tree lists `internal/` packages one per line and has no line for the new one.

### [NIT] A stand-in exception is named incompletely

**Location:** `internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_LandsABatch`
**Issue:** The added entry on session fakes requires the exception to be named in each test's description.

## Rejected

- `Loosened-Check` trailer for the removed `TestFinalize_LockFreePassStops` row, whose cause is no measurement: the row asserted a read the change deletes, so there is no behaviour left to measure.
- Removed lock-free tests and the "finalize lost races below 0" config row without trailers: they asserted behaviour and a key the decision record removes. The one behaviour that survives, the front-of-queue retake, is in F7.
- `internal/fabriccli` importing `internal/landingqueue` as a fabric-isolation breach: the rule's list does not name that knowledge, and the decision record names the site.
