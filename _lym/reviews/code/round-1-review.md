---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/runpusher/parent.go#settleParent
    summary: "A takeover that cancels a pusher during a hand-over records a held-back failed push, though the change says a cancelled push writes no record or notice."
    fix: "In internal/runpusher/parent.go, return ctx's error right before each of the two `held.record(deps.Parent)` calls. In settleParent, inside `if held.standing()`, add `if err := ctx.Err(); err != nil { return pushed, err }`. In SettleRefused, add `if err := ctx.Err(); err != nil { return err }` after the `!held.standing()` branch. pushUntilLevel already returns ctx's error once attemptPush fails under an ended context, and the hand-over stays in the entry's HandOvers, so the next pass makes it again. Extend both docstrings with one sentence: an ended ctx records no refusal and returns its error. Add a row to the table in internal/runpusher/parent_cases_test.go that holds the AFailedHandOverIsRefusedAndStaysOwed row: give the table a bool field that makes the HandOver stand-in cancel a per-row context and return that context's error, pass that context to settleParent, and expect wantErr context.Canceled, wantHeld one:rec-one, wantHandedOver, wantHandOvers one to owner, and no wantRefusals."
    origin: lens:code-correctness
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/runpusher/inprocess.go#hostedHolderReleaseWait
    summary: "The one-minute release wait does not cover the longest steps a cancel leaves running, and its comment names the wrong ones."
    fix: "In internal/runpusher/inprocess.go set hostedHolderReleaseWait to 2 * time.Minute. Replace the second line of its comment with: Its longest steps that a cancel does not end are a nap of a minute in the machine's wait on a host, and two lock waits of half a minute each, one after the other. Change `A holder still blocked a minute after the cancel keeps the lock.` in internal/runpusher/doc.go to two minutes. In _lym/landing/summary.md change `waits up to a minute for the lock`, `ignores the cancel for that minute` and `The one-minute wait of the takeover covers them` to two minutes, and add the host-wait nap to the bounded waits that run out. Unverified: how long the local git steps between these waits take, so two minutes covers the waits read in the code and is no proven upper bound."
    origin: lens:code-correctness
  - id: F3
    severity: MEDIUM
    class: scope
    location: pattern/PATTERN-pair-remote.md:32
    summary: "The pattern, the runpusher package doc and the change description claim more than the code does: unbounded waits for local record locks take no context, and the change description does not name them."
    fix: "Narrow the three texts to what the code does. In pattern/PATTERN-pair-remote.md replace the sentence `So every remote git call and every unbounded lock wait of a pusher ends with the context the pusher runs under.` with: So every remote git call of a pusher, and every unbounded wait of it for a push lock, the push round lock or the remote-refs lock, ends with the context the pusher runs under. In internal/runpusher/doc.go replace `The cancel ends the holder's waits, its remote git calls and its unbounded lock waits.` with: The cancel ends the holder's wait for its next attempt, its remote git calls and its unbounded waits for a push lock, the push round lock and the remote-refs lock. Extend the next sentence there so it also says the cancel ends no wait for the lock of a local record, such as the push ledger or the board's write lock. In _lym/landing/summary.md add a bullet under `## Design decisions`: Unbounded waits for the lock of a local record, such as the push ledger and the board's write lock, take no context; a holder of such a lock that never lets go still needs a restart of the dobby. The sites are pushledger.Update, MarkMilestone and List, the helpers in internal/state/state.go, and Bolt's write lock at internal/fabricengine/bolt.go:100."
    origin: lens:code-scope
  - id: F4
    severity: LOW
    class: design
    location: internal/runpusher/inprocess.go#endHostedHolder
    summary: "Racing takeovers can cancel a healthy new holder, or log that a pusher which did end did not end."
    fix: "Give endHostedHolder a `since time.Time` parameter and pass record.Since from its call in endHolder (internal/runpusher/holder.go). After the hostedHolders.Load that found a cancel, and before keepProcessStacks, call readHolder(t); return its error if it fails, and return false with no stacks and no cancel when the record's Since does not equal since. lockAsHolder writes the record before lockForRun stores the cancel, so a cancel of a newer holder is always met by that holder's own record. In the `!free` branch read the holder again, and log the did-not-end warning only when Since still equals since. lockOrTakeOver already reads the holder again before it notes a failed takeover, so it needs no change. Unverified: lockAsHolder only logs a holder record it could not write, and the comparison then reads the older record."
    origin: lens:code-correctness
  - id: F5
    severity: LOW
    class: consistency
    location: internal/battencli/inprocess.go#RunPassInProcess
    summary: "The end of an in-process batten pass's context now also kills its running remote git calls, and neither the function's doc nor the change description says so."
    fix: "In the doc comment of RunPassInProcess replace `A wait there ends when the pass's context ends.` with: A wait there ends when the pass's context ends, and so does a remote git call that runs under it. In _lym/landing/summary.md, in the last paragraph of `## Behaviour to know in review`, add: A batten pass run inside the dobby has its running remote calls ended the same way when its run is cancelled."
    origin: lens:code-affected-set
  - id: F6
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:56
    summary: "The changed tier 0 test TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet was not run by the latest passing verify, and the change description does not say so."
    fix: "Add to `## Not run` in _lym/landing/summary.md: The verify call did not run the changed test `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`; `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'` runs it."
    origin: handler
  - id: F7
    severity: LOW
    class: design
    location: internal/lock/lock_test.go:60
    summary: "The cancelled lock wait subtest cancels before the wait is known to have started, so it can pass through the early context check alone."
    fix: "In the subtest `a cancelled wait returns and never keeps the lock`, pass AcquireWriteLockContext a small test context type that embeds context.Context and overrides Err: it reads the embedded Err, then closes a `checked` channel once, then returns what it read. Wait on `checked` before calling cancel. AcquireWriteContext reads Err once before it starts to wait, so the cancel then always meets the wait. Unverified: that the subtest fails once the select on ctx.Done in internal/lock/oslock/oslock.go is broken; check it by removing that case locally and restoring it."
    origin: handler
  - id: F8
    severity: LOW
    class: consistency
    location: internal/pairteardown/handover.go:50
    summary: "Docs of context-taking calls on the pusher's path still describe the context as a pause gate only, though its end now also ends a running remote call."
    fix: "Add one sentence, `The end of the context also ends a remote git call that runs under it.`, to the docs of RunPush.Context (internal/pairteardown/handover.go), HandOverRequest's Context field (internal/fabricengine/handover.go, the field after Notifier), PullBolt and the owner write request's Context field (internal/boardengine/ownerset.go), and Registration.Context (internal/boardengine/registrysetter.go). In the doc of Bolt.Sync (internal/fabricengine/bolt.go) say instead that the end of ctx also ends an unbounded wait for the lock."
    origin: lens:code-affected-set
  - id: F9
    severity: LOW
    class: consistency
    location: internal/lymdirs/dirs.go#PusherDirName
    summary: "The doc of PusherDirName calls the kept file a copy of the pushers' standard error, but for a hosted holder it holds the host's goroutine stacks."
    fix: "Replace the line `and the copy of it a takeover keeps from a stalled holder.` with: and the file a takeover keeps the goroutine stacks of a stalled holder in."
    origin: lens:code-affected-set
---

The diff builds what the board entry asks for.
The host keeps a cancel per target, a takeover inside the host keeps the stacks and cancels that pusher alone, and a takeover from another process still refuses.
No finding blocks.
F1 to F3 concern what the entry asked to check first: whether every blocking call on the pusher's path honours cancellation.

Checks run in this review:

- `go vet` on the changed `runpusher`, `gitexec`, `gitrepo`, `fabricengine`, `boardengine`, `loomcli`, `beamcli`, `pairteardown`, `lock` and `lock/oslock` packages reported nothing.
- `lym gate test --tier 0` on `runpusher`, `lock`, `lock/oslock`, `hostwait` and `gitexec` ended with 283 passed, 0 failed and 17 skipped.
- The `cmd/lym` file-length test of F6 passed.
- No integration tier was run here, and F1, F2 and F4 were traced in the code, not reproduced.

### [MEDIUM] A cancel during a hand-over is recorded as a refused push

**Location:** `internal/runpusher/parent.go`, `settleParent` and `SettleRefused`, fed by `payOwedSteps`

**Issue:** `HandOver` now runs under the pusher's context, so a cancel makes it fail.
`payOwedSteps` turns every `HandOver` failure into a held-back reason and returns no error.
`settleParent` reads the context only on entry, so it goes on to `RecordRefusal`, which writes a failed-push record of class `PushFailureHeldBack` through `fabricengine.RecordPushFailure`.
That class is not an owed one, so the target reads as refused until a later settle clears it.
The pusher that took the lock over is the one that then declines.
The change description says a push ended this way "writes no failed-push record or notice".
The check in `pushUntilLevel` comes after the record is written.

### [MEDIUM] The release wait is shorter than the steps a cancel leaves running

**Location:** `internal/runpusher/inprocess.go`, `hostedHolderReleaseWait`

**Issue:** The comment names one lock wait of half a minute and the pipes of a killed git as the longest steps.
Three paths are longer:

- A call in a standing host wait naps for up to `hostwait.ProbeInterval`, one minute, through `time.Sleep`, and `Wait` reads `Cancelled` only before a nap.
  That nap alone can use nearly the whole release wait.
- A pair's push waits up to 30 s for the teardown lock and then up to 30 s for the push lock, and neither wait reads the context.
- `pushOwnerCommit` reads a busy push lock as "still ahead" and repeats a lock wait of a second and a sleep of a second, from its third attempt to its twentieth.

When the wait runs out, the owed entry says that only a restart of the dobby frees the lock, and starts are held back for an hour, though the holder lets go moments later.
The second and third paths need another holder on those locks at the same time.

### [MEDIUM] The texts claim that every unbounded lock wait ends with the context

**Location:** `pattern/PATTERN-pair-remote.md:32`, `internal/runpusher/doc.go`, `_lym/landing/summary.md`

**Issue:** A pusher takes the push ledger's lock on every pass through `pushledger.Update`, which calls the context-free `lock.AcquireWriteLock`.
The JSON helpers in `internal/state` and the Bolt's write lock do the same.
The board entry asks to check that every blocking call honours cancellation, so a remainder has to be named.
The change description lists the exceptions it accepted and leaves this one out.
These locks cover short local file work, so naming the exception is enough.
This is a wrong sentence in a background file, not a breach of the pattern's rule line, so it is not BLOCKING.

### [LOW] Racing takeovers can act on the wrong holder

**Location:** `internal/runpusher/inprocess.go`, `endHostedHolder`

**Issue:** The function loads whatever cancel stands under the lock path and never compares it with the holder judged stalled.
A second takeover that starts while the first one waits can cancel the first one's fresh pusher, in a very small window.
More likely, it polls that healthy pusher's lock until its wait ends and then logs that the stalled pusher did not end and needs a restart.
No push is lost in either case.

### [LOW] The effect on in-process batten passes is not described

**Location:** `internal/battencli/inprocess.go`, `RunPassInProcess`

**Issue:** The pass carries its own cancellable context on its network calls, and a cancel of the run ends it.
Before this change that ended only waits at the gate.
It now also kills a running fetch or push.
The doc still names the wait alone, and the change description names a claim as its example of other callers.

### [LOW] A changed test left unrun is not named

**Location:** `_lym/landing/summary.md`, `## Not run`

**Issue:** The diff changes the ratchet that `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` checks, and the latest passing verify did not run that test.
It passed when this review ran it, so only the account is incomplete.

### [LOW] The cancelled lock wait may never be exercised

**Location:** `internal/lock/lock_test.go:60`

**Issue:** The subtest starts the waiting goroutine and calls `cancel()` at once, with no sign that the wait has begun.
`AcquireWriteContext` returns early when the context has already ended, with the same error the subtest expects.
The subtest therefore passes even when a cancel during the wait does nothing.

### [LOW] Context docs name only the pause gate

**Location:** `internal/pairteardown/handover.go:50` and the sibling docs named in the fix

**Issue:** The change updated some docs, such as those of `SyncOptions.Context` and `ReconcileOptions`, and left others that carry the same context.
`RunPush.Context`, which the pusher itself passes, is among those left.
A caller reading them would not learn that ending the context kills a running push.

### [LOW] The kept file is described as a copy of standard error

**Location:** `internal/lymdirs/dirs.go`, `PusherDirName`

**Issue:** A takeover of a hosted holder writes the goroutine stacks of the whole host to that file, which are no copy of the stderr file.

## Rejected

- Lens code-scope 2, the removed subtest "release succeeds after acquire": the change description discloses it, and "acquire after release succeeds" still asserts the same release, so no check is lost.
- Lens code-affected-set 1, the part on the teardown-lock poll: it is a bounded wait, which the change description names as running out; its length is covered by F2.
- The push retry in `pushretry.go` sleeps without reading the context: the delays are a few seconds, and the next attempt ends on the cancelled context, so it holds the lock briefly.
- A cancelled round runner reports its own already answered push as cancelled: the push stays owed and the next pass finds the branch level, so nothing is lost.
- No test cancels the runner of a push round while other processes' pushes are queued: a break there would fail those pushes for a retry and lose no data, so the test-economy rule asks for no test.
- No `Root-Cause:` trailer: the board entry asks to build a recovery that an earlier run left out on purpose, not to fix a defect.
