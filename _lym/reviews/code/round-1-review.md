---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go:688
    summary: A lone leader whose locked merge-in moved its task head is left out of its own rebuilt batch, after the whole chain gate ran, and then gates alone again, so the joiner and the leader pay more gates than before the change.
    fix: "Before the lone gate is watched, make the leader's queue entry name the task head the locked merge-in left. In internal/landingshed/finalize.go gateAndFix, right before the fz.checkGate call, when fz.join.watch holds the run's slug alone and fz.mergedUpToDate is false, read the run's own entry with fz.deps.Queue.Read(fz.deps.Slug), set its TaskHead to fz.deps.TaskHead(), and write it back with fz.deps.Queue.Join. A failed read or write clears fz.join.watch, so the gate runs unwatched and is logged. Then takeBatch, BuildChain and landPrefix's atEntryHead check all see the merged head. Unverified: that fabricengine BuildChain merges a task head that already holds the chain's base cleanly. If it does not, the fallback is to clear fz.join.watch in that case, so the lone gate is not watched when the locked merge-in brought parent commits. Add a phase to TestFinalizeQueue_LandsABatch in internal/loomcli/finalize_queue_batch_test.go where the parent moves between the leader's lock-free merge and its lock, and assert that one gate, over the chain, runs to its end."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/finalize_queue_batch_test.go:144
    summary: No test covers a young chain gate, a batch of two or more, being stopped by a joining run. If the joined check in leadBatch broke, the cancelled gate's zero result would read as a pass and the chain would land ungated.
    fix: "Add a phase to TestFinalizeQueue_LandsABatch in internal/loomcli/finalize_queue_batch_test.go, beside ARunJoiningWhileALoneLeadersGateIsYoungLandsInItsBatch. A leader queued with one other run has its chain gate stopped by a third run that joins while the gate is young. Assert that the recorded gate runs hold exactly one completed run, over the rebuilt three-run chain commit, and that all three runs land. The guard it pins is the fz.join.joined check at internal/landingshed/finalize_batch.go:469."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/landingshed/finalize_join.go:1
    summary: The board entry is a defect report, giving what was seen and what was expected, and no commit of the range carries the Root-Cause trailer the rubric asks for on a bug fix.
    fix: "Give the next commit of the range a Root-Cause trailer that names the defect the diff removes: a leader that found no other queued run gated as a batch of one, with no way for a run that queued seconds later to enter that gate, and the waiting run then pre-verified against the parent tip the leader was about to move."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: pattern/PATTERN-daemon-wakeups.md:39
    summary: The join watch entry says it reads the queue every five seconds while a batch leader's gate runs. The code reads only until TakesUntil and once at it. The entry also lists the watch among unbounded waits that back off while idle, but its poll is fixed and has its own deadline.
    fix: "In pattern/PATTERN-daemon-wakeups.md, reword the join watch bullet: it reads the landing queue every five seconds from the start of a batch leader's gate until landing.batch_restart_min has passed, and once more at that time, and it spawns nothing. Since the watch ends by its own deadline, state that it is listed like the batch wait, whose minutes bound it, so a reader does not take its fixed poll for a breach of the back-off rule."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/landingshed/doc.go:95
    summary: internal/landingshed/doc.go and pattern/PATTERN-landing.md say a leader marks each gate of its batch. Only the first gate after each take of the batch is marked and watched; rebuild gates and bisection gates in leadBatch run with fz.join.watch nil, so no mark stands for them.
    fix: "In internal/landingshed/doc.go, replace \"A leader marks each gate it runs for its batch in the landing queue\" with wording that it marks the first gate it runs after each take of its batch, the batch of itself alone included. In pattern/PATTERN-landing.md's Late arrival bullet, replace \"marks each gate of its batch\" the same way."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/dirs.go:107
    summary: The LandingQueueDirName doc says each parent's directory holds one entry per queued run and at most one move mark. It now also holds at most one gate mark.
    fix: "In the LandingQueueDirName doc comment in internal/lymdirs/dirs.go, add the gate mark to what each parent's directory holds: at most one move mark and at most one gate mark."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:369
    summary: The package tree describes internal/landingqueue/ as holding its entries, their outcomes and the move mark, which leaves out the gate mark the diff adds.
    fix: "In docs/overview.md's package tree line for internal/landingqueue/, add the gate mark to what the package holds, after the move mark."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:29
    summary: The list of caches under .lym names the landing queue's entries and move mark, but not the gate mark, which lives in the same never-tracked directory.
    fix: "In pattern/PATTERN-lym-files.md, extend the list item naming the landing queue's entries and move mark to include its gate mark."
---

### [BLOCKING] A lone leader whose locked merge moved its task head is left out of its own rebuilt batch

**Location:** `internal/landingshed/finalize.go:688`, with `leadQueued` in `internal/landingshed/finalize_join.go`

**Issue:** `joinQueue` writes the leader's entry `TaskHead` before the lock (`internal/landingshed/finalize_queue.go:60-80`), and nothing updates it afterwards.
For a lone leader, `landUnderLock` runs `mergeAndGate` under the lock.
When the parent moved after the leader's lock-free merge, `mergeParent` makes a merge commit on the task branch (`finalize.go:1568-1593`, `fz.mergedUpToDate` false).
A joiner then stops the watched lone gate, and the loop's `fz.join.joined` branch calls `leadQueued` again.
`leadBatch` builds the chain from the entries' `TaskHead`s and gates the chain commit fully (`finalize_batch.go:465`).
`landPrefix` then finds the leader off its entry head (`finalize_batch.go:876-879`), leaves it out and lands nothing.
On the rebuild, `members[0].entry.Slug != leader` returns false (`finalize_batch.go:427`), and the leader gates alone again with no watch.
The joiner skipped its pre-verify because the mark could still take it, so it gates again under the lock.
Total cost: a partial gate, a full chain gate that lands nothing, a full lone gate, and the joiner's own gate.
That is worse than the behaviour the issue reports.
The trigger is the case the feature serves: a run that waited behind a holder who then landed and moved the parent.

### [MEDIUM] No test covers a young chain gate stopped by a joining run

**Location:** `internal/loomcli/finalize_queue_batch_test.go:144`

**Issue:** The only flow test of a stopped gate stops a lone gate.
When a chain gate is stopped, `gateChainCommit` returns a zero result with an empty reason (`internal/landingshed/finalize_batch.go:677-678`), and `judgeBatchGate` reads an empty reason as a pass (`finalize_batch.go:175`).
Only the `fz.join.joined` check at `finalize_batch.go:469` keeps `landPrefix` from landing a chain whose gate was cancelled.
That check guards against landing unjudged code, and no test fails if it breaks.

### [MEDIUM] No commit carries the Root-Cause trailer for the reported defect

**Location:** `internal/landingshed/finalize_join.go:1`

**Issue:** The amended board entry is the issue's defect report: a wasted second gate, with what was seen, what was expected and the workaround.
The rubric asks a commit of the range to carry a `Root-Cause:` trailer when a decision record alone asks to fix a bug.
None of `7a87a79a0`, `6f67574d1` and `61418e3a0` carries one.

### [LOW] The daemon-wakeups entry for the join watch misstates when it reads

**Location:** `pattern/PATTERN-daemon-wakeups.md:39`

**Issue:** The entry says the watch reads the queue "every five seconds while a batch leader's gate runs".
`watchForJoiner` (`internal/landingshed/finalize_join.go`) reads only until `TakesUntil`, once at it, and then returns while the gate goes on.
The entry also sits in the list of unbounded waits that back off while idle, but the poll is a fixed five seconds bounded by `landing.batch_restart_min`.

### [LOW] The docs say every gate of a batch is marked; only the first after each take is

**Location:** `internal/landingshed/doc.go:95`

**Issue:** `gateWatched` consumes `fz.join.watch` on its first call.
`leadQueued` sets it only once per `takeBatch`, so a rebuild gate inside `leadBatch` and every bisection gate run unmarked.
A run that joins during one of those gates finds no mark and pre-verifies as before.
The same overclaim stands in `pattern/PATTERN-landing.md`'s Late arrival bullet.

### [LOW] The LandingQueueDirName doc omits the gate mark

**Location:** `internal/lymdirs/dirs.go:107`

**Issue:** The doc lists each parent directory's entries and move mark only.
The diff adds a gate mark there (`internal/landingqueue/queue.go:36`), and the package's own `doc.go` names it.

### [LOW] The overview's package tree omits the gate mark

**Location:** `docs/overview.md:369`

**Issue:** The `internal/landingqueue/` line names its entries, their outcomes and the move mark, but not the new gate mark.

### [LOW] The PATTERN-lym-files cache list omits the gate mark

**Location:** `pattern/PATTERN-lym-files.md:29`

**Issue:** The list names the landing queue's entries and move mark as `.lym` caches.
The gate mark is a third file in the same never-tracked directory.

## Rejected

- A killed gate coming back as a failing result with a nil error, which would drop the stop: `verifyrun.runTied` returns an error whenever `ctx.Err()` is set after a non-nil wait error (`internal/verifyrun/run.go`), and `runAndRecord` and `checkResult` pass it on, so a cancelled gate always returns an error.
- An unbounded spin in the `landUnderLock` loop or `leadQueued` after `retried` moved: every restart needs a joining slug outside `fz.join.seen`. `retried` is still set on the one merge-in-required retry, and the join `continue` never reaches `mergeOnGitHub`, since only a leader joins and a leader never has `landing.merge`.
- `fz.join.watch` left set by `checkGate`'s pre-verified early return: under the lock, a leading run's pre-verify does not stand, so the parent moved and the merge-in is not up to date. The early return is unreachable for a watched gate, and the deferred reset clears the watch at the end of the pass anyway.
- A joining run that misses the leader's last poll: `joinQueue` writes the entry before `preVerify` reads the mark, so a run that sees `TakesUntil` ahead is already queued when the leader makes its last read at that time. A run the rebuilt batch does not take gates under the lock, which is the Bound the change description states.
- The feature being inert in production: `internal/loomcli/landingdeps.go` wires `Gather.Now` to `time.Now` and `Gather.Sleep` to `sleepContext`, and the mark's PID and start time come from `loopLockOwner`, the same identity the queue entries carry.
- The two-way door: older binaries never list `gate.mark`, since `Entries` reads `.json` files only, and the new key in a default or worktree layer draws only an unknown-key warning there. `landing` covers what the diff can break.
- Scope: every change traces to the entry's goal of a late run joining a young gate. The entry offers pre-verifying onto the holder's head only as a lesser fallback, and the change description declines it openly.
