---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go#runFixer
    summary: A pre-verify gate failure can run the fixer on a run that another holder's batch landed during that gate, so the fixer's commits and a spent attempt are dropped silently
    fix: "The pre-verify gates while the run's queue entry has no outcome, so a lock holder's `takeBatch` (internal/landingshed/finalize_batch.go) may take and land the run meanwhile. `keepOutOfBatches` returns nil for an entry that already has an outcome, so `runFixer` still spawns the fixer. Add a bool field to `Finalize`, such as `preVerifyOvertaken`. In `runFixer`, before `keepOutOfBatches`, when `fz.lockHeld` is false and `fz.deps.Queue` is not nil, read the run's entry with `fz.deps.Queue.Read(fz.deps.Slug)`. When it is found with `landingqueue.OutcomeLanded`, set the field, log it, and return nil without spawning the fixer or charging an attempt. In `preVerify`, clear the field before `gateAndFix`. When `gateAndFix` returns nil with the field set, return `nil, true` without keeping a pass, so the loop's `mergeUnlocked` finds the landed entry at the unchanged head and the locked pass finishes it through `landHeld`. Add a row to `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` whose failing pre-verify finds the entry landed by another run, wanting no fixer turn. Unverified: whether the gate fixture can set the queue outcome from inside the scripted verify."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1527
    summary: The overview's Finalize paragraph still says the run gates under the lock and the holder batches every queued run, which the pre-verify and its landing on a standing pass now contradict
    fix: "In the `Finalize` paragraph of docs/overview.md, after the sentence on `landing.batch_wait_min`, add sentences matching what the code does. While another live run holds the parent lock, Finalize first gates its lock-free merge with no lock held and runs the merge fixer on a failure then; a fixer change sends it back to the lock-free merge. Under the lock, a run whose task head and parent head are those that gate passed leads no batch, runs no gate and lands alone. Qualify the sentence \"Under the lock it merges the parent again, then runs the `finalize` gate key ...\" so it excepts that run."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/landingshed/finalize_preverify_test.go#TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock
    summary: No test pins that a task head moved after the pre-verify passed is gated again under the lock; dropping the head check in checkGate or preVerifiedStands would land a tree no gate saw
    fix: "Add one row to the table of `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` whose `guard.sleep` hook moves the task head to a new commit while the run waits for the lock, with the parent unmoved. The row wants `wantLockAtVerify: []bool{false, true}`. Unverified: which fixture field moves the task head outside a fixer turn; `fx.turn` moves it inside one, so find the head seam `newFinalizeGateFixture` wires for `TaskHead`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/doc.go:91
    summary: The package doc still says every holder with no outcome leads a batch, and that a run landing alone gates under the lock, against its own new lines on a pre-verified run
    fix: "In internal/landingshed/doc.go, extend line 91 (\"A holder whose entry has no outcome ... leads a batch of the queued runs.\") to except a run whose pre-verify still stands. Extend line 103 (\"A run that lands alone merges the parent again and gates the merged tree under the lock.\") to say a pre-verified run whose merge-in brings no parent commits gates nothing there."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmwire/pairing.go:32
    summary: SlotsFlag now crosses builds through the update restart, which re-execs the new binary with the server's own arguments, but its doc does not pin it unchanged as SwappedFlag's does
    fix: "In the `SlotsFlag` doc comment in internal/farmwire/pairing.go, add the sentence SwappedFlag carries: a server of one build passes it to a server of another on its restart after an update, so it never changes in a later build."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go:387
    summary: A first pass that pre-verified still waits in gatherBatch for runs to batch with, though a standing pre-verify keeps it from leading any batch
    fix: "In `Call` in internal/landingshed/finalize.go, change the condition before `fz.gatherBatch` from `if !front` to `if !front && fz.preVerified.taskHead == \"\"`. Add a comment saying a pre-verified run leads no batch while its pass stands. A parent that moves meanwhile makes the run lead without the gather wait."
  - id: F7
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/landingshed/finalize_preverify.go#preVerify
    summary: The entry asks the waiting run to merge the parent's head into a scratch tree, while the diff gates the task worktree the lock-free merge leaves, and no added entry records that choice
    fix: "Two choices for the parent. Accept the task worktree, recommended: the lock-free merge already leaves it holding the parent's tip, the merge fixer works there, and nothing moves on the parent. Or build a separate scratch tree for the pre-verify's merge and gate, which the fixer's change would then have to reach."
---

### [MEDIUM] A pre-verify fixer can run on a run a batch already landed

**Location:** `internal/landingshed/finalize.go#runFixer`, reached from `internal/landingshed/finalize_preverify.go:746`

**Issue:** The pre-verify gates while the run's queue entry has no outcome, so it stays a batch member candidate for the lock holder's `takeBatch`.
A holder can therefore land the run during the pre-verify's gate.
When the pre-verify's own gate then fails, `keepOutOfBatches` (`finalize_queue.go:229`) returns nil because an outcome is set, and `runFixer` spawns the fixer anyway.
The fixer commits, `preVerify` returns `again`, and under the lock `actOnOutcome` finds the landed commit on the parent and answers `queueHeld` (`finalize_queue.go:116-121`).
`landHeld` lands nothing more, so the fixer's commits are dropped and an attempt is spent.
Before this change the fixer ran only under the lock, after `actOnOutcome`.

### [MEDIUM] docs/overview.md's Finalize paragraph does not describe the pre-verify

**Location:** `docs/overview.md:1527`

**Issue:** Lines 1532-1537 say the run waits in the queue, the holder gates and lands queued runs together, and under the lock the run merges and runs the `finalize` gate key.
A pre-verified run now gates before the lock, leads no batch and runs no gate under the lock (`finalize.go:645`, `finalize_preverify.go:846`).
The diff edits this file for `gate.farm.slots` but leaves the landing paragraph stale.

### [MEDIUM] No test pins the task-head check of a standing pre-verify

**Location:** `internal/landingshed/finalize_preverify_test.go#TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`

**Issue:** The rows move only the parent, or the head through a fixer before `preVerify` resets its pass.
No row moves the task head between a passed pre-verify and the locked pass, so removing the head comparison in `checkGate` or `preVerifiedStands` fails no test.
That comparison guards landing a tree no gate saw.
The owner checks' run-scope reconcile can fast-forward the task branch under the lock (`finalize.go:603-606`).

### [LOW] landingshed's package doc keeps two lines the pre-verify contradicts

**Location:** `internal/landingshed/doc.go:91`

**Issue:** Line 91 says a holder with no outcome leads a batch, and line 103 says a run landing alone gates under the lock.
The doc's new lines 82-83 say a run whose pre-verify stands leads no batch and gates nothing.

### [LOW] SlotsFlag's doc does not pin the flag across builds

**Location:** `internal/farmwire/pairing.go:32`

**Issue:** `restartAs` (`internal/farmserve/restart_linux.go:18`) re-execs the updated binary with the server's own arguments, which now carry `-slots` when `gate.farm.slots` is above 0.
A build that drops or renames the flag exits 2 on that restart (`cmd/lymfarm/main.go`, "Every mode exits 2 on a command line it does not know").
`SwappedFlag`'s doc states that it never changes for this reason; `SlotsFlag`'s does not.

### [LOW] A pre-verified first pass waits for a batch it will not lead

**Location:** `internal/landingshed/finalize.go:387`

**Issue:** `Call` runs `gatherBatch` on every first pass, after `preVerify`.
While the pass stands, `preVerifiedStands` keeps the run from leading (`finalize.go:645`), so up to `landing.batch_wait_min` of that wait only delays its landing.

### [LOW] Task worktree in place of the scratch tree the entry names

**Location:** `internal/landingshed/finalize_preverify.go#preVerify`

**Issue:** The entry's first Idea bullet says the waiting run merges the parent's head "into a scratch tree".
The diff gates the task worktree, as the change description's first design decision states.
The outcome matches the entry's intent, but no added entry records the choice, so the parent rules on it.

## Rejected

- Test economy, folding `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` into `TestFinalize_MergesWithNoLockAndGatesUnderTheLock` (lens code-tests): the new test covers a behavior no existing test covers, the pre-verify with another lock holder. It is already one table-driven test, so a merge would only widen the older test's fixture.
- Merge danger, the `two-way` door: the farm's start-script and restart arguments carry `-slots` only when an operator sets a count above 0. A rollback whose restart refuses the flag is recovered by the next `lym gate farm start`, which writes a script without it. F5 covers the flag's stability.
- The fixer ending `fixed` with no new commit, which leaves the pre-verify keeping a pass over a gate that failed: a `fixed` end needs the fixer's own landing gate check to pass over that head (`fixerrun.go:227`). The pass it keeps is a real one.
- `checkGate`'s shortcut, which compares only the task head and not the parent tip: it fires only when the merge-in found the task already holding the parent's tip. The landed tree is then the gated task head's tree.
