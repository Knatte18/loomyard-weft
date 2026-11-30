---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_gather.go#gatherBatch
    summary: "gatherBatch reads the caller's own queue entry once, before the loop, so a caller that another run's batch lands, or marks failed or conflict, during the wait sleeps on for up to landing.batch_wait_min before it reaches the lock and finds its outcome"
    fix: "In gatherBatch, move the own-entry read into the loop, before the queueHoldsFullBatch call: each poll calls fz.deps.Queue.Read(fz.deps.Slug), returns stop(\"the queue entry\", err) on an error, and returns nil when the entry is not found or its Outcome is not empty. Drop the read before the loop, keeping the window, Runs, Queue, MemberDeps and BatchSize exits there. Add a TestGatherBatch row whose Sleep gives the own entry the landed outcome (queue.SetOutcome(\"own\", landingqueue.OutcomeLanded, \"c1\")) at the first sleep while sib stays due, wanting a wait of 5s."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_gather.go#timeToFinalize
    summary: "An overdue run is due forever: the estimate takes off at most the current row's median, so a run that outstays that median keeps an estimate of the later rows' medians, which for a run at PR-Review awaiting the operator (it lands through GitHub and never joins), a run blocked on a gate slot or Drift-Await, or a dead run whose status still reads running, is about 0, and every landing on the parent waits out the whole window"
    fix: "In timeToFinalize, take the window as a parameter and return 0, false when the time spent in the current row exceeds that row's median plus the window, so an overdue run gets one window of grace and is then not waited for; runsDue passes deadline.Sub(start) (pass the window into runsDue from gatherBatch). Update the doc comments of timeToFinalize and gatherBatch, the Gather bullet of pattern/PATTERN-landing.md and the change description's estimate section to say an overdue run stops counting. Add TestTimeToFinalize rows for a run past its median by less than the window (known) and by more (not known), and a TestGatherBatch row with a sibling at Describe entered 20 minutes before the wait, wanting 0 waited."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/landingshed/finalize_gather.go#timeToFinalize
    summary: "A sibling already at Finalize that has not yet joined the queue (still in its owner checks, lock-free merge or conflict session, all of which Finalize.Call runs before joinQueue) is never waited for, though it is the sibling nearest to joining; the change description's claim that such a run has either already joined or never joins is false"
    fix: "Choose one. (a) Wait for it: in timeToFinalize, return 0, true for a run whose current row is Finalize (at == finalize), keep false for a run past Finalize, change the AtFinalize row of TestTimeToFinalize to want 0, true, and accept that a Finalize-row sibling landing through GitHub is waited for until F2's grace runs out (or leave such a sibling out in readGatherRun through its beam.pull_request lookup, dobbyengine.LookupPullRequest, whose chain construction from loomcli is unverified). (b) Keep the exclusion, and rewrite the change description's bullet 'Runs at Finalize or past it are not waited for' in _lym/landing/summary.md to say that a run at Finalize that has not joined yet is missed by choice, with the reason. Either way the summary's current reason must go."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/landinggather.go#readGatherRun
    summary: "gatherRuns and readGatherRun have no test, so nothing pins that Slug matches the queue entry's slug, ParentBranch comes from the origin record, Running maps StateRunning, or that a run with no worktree, origin record or status file is left out; a wrong field silently turns the wait off or makes it wait for runs that never join"
    fix: "Add a test in internal/loomcli beside the other hub-fixture tests (internal/loomcli/hubfixture_helper_test.go is the existing helper, at the integration tier those files use) that builds a hub with one board task holding a run, writes its origin record and its self-run status file with current_producer, state running and two history entries, and asserts readGatherRun returns the GatherRun with Slug, ParentBranch, Rows (the recipe's row names), Current, Running and History as written; add rows for a missing status file and a missing worktree, each wanting found false. The helper's exact constructors are unverified; read hubfixture_helper_test.go first."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/landingshed/finalize.go#Call
    summary: "No test pins that Finalize.Call runs the batch wait between joinQueue and landUnderLock, or that a pass back from a fixer skips it; every Finalize test uses envkit.LandingDeps with BatchWaitMin 0, so dropping the call or the !front guard passes every test"
    fix: "Add a Finalize test on envkit.LandingDeps with Config.BatchWaitMin 10, BatchMax 3, a Gather.Runs returning one running sibling on the fixture's parent that is due (current row Describe in a recipe whose rows end in Finalize), and a Gather.Sleep that counts its calls and returns nil. Assert a first pass sleeps at least once, and a run whose attempt record shows a let-through fixer change (the state returningFromFixer reads) sleeps never."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/landingshed/finalize_gather_test.go#TestGatherBatch
    summary: "Several exits and branches of the wait have no row: a pause covering the run and a failed pause read, an own entry that is missing or already has an outcome, a failed own-entry or Entries read, queueHoldsFullBatch leaving a dead entry out, rowVisits taking LastAt for a folded entry, and rowMedians dropping a visit with no positive length"
    fix: "Add TestGatherBatch rows, each with sib due and wanting 0 waited unless stated: PullRequest.PauseCovered returning true; PauseCovered returning an error; own entry joined with OutcomeFailed; no own entry joined; a queued entry 'other' that is dead under an Alive keyed on its PID with BatchMax 2, wanting the full 10 minutes. Add to TestRowMedians a run whose history holds an entry with LastAt later than At (the median taken to LastAt) and an entry whose At equals its StartedAt (not counted)."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_gather.go#rowVisits
    summary: "rowVisits spans a visit from the first entry's start to the last entry's verdict, so a halt, pause or operator gap between two consecutive calls of one row counts as time in that row, inflating the medians and the estimates, although HistoryEntry defines that gap as time no step ran"
    fix: "Give rowVisit a length field: rowVisits adds each entry's own span, from StartedAt to LastAt or At, to the visit it joins, skipping an entry with no StartedAt or no positive span; rowMedians takes visit.length instead of end minus start, and drops a visit whose length is 0. Keep start and end for rowEnteredAt. Add a TestRowMedians run with two consecutive Code entries separated by an hour's gap, wanting the median of their summed spans."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/landingshed/finalize_gather.go#gatherBatch
    summary: "A failed PauseCovered read ends the wait with no log, while gatherBatch's doc comment says a failed read ends the wait with a Warn"
    fix: "In gatherBatch, split the pause check: on err != nil return stop(\"the pause record\", err); on paused return nil."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-landing-halts.md:6
    summary: "The orch role's landing-halts file and the Finalize row comments of the darn, jacquard, hardener and sampler recipes still say Finalize merges with no lock held and then waits in the parent lock's queue, leaving out the new wait of up to landing.batch_wait_min that docs/overview.md now names"
    fix: "In contracts/orchrole/role-landing-halts.md line 6, after 'with no lock held and no gate,' insert 'then waits up to `landing.batch_wait_min` for other runs on main estimated to reach Finalize within that time,' before 'then waits in the parent lock's queue'. In the Finalize row comment of contracts/recipes/darn-recipe.yaml, jacquard-recipe.yaml, hardener-recipe.yaml and sampler-recipe.yaml, insert the same clause, with 'its parent' for 'main', after 'with no parent lock held,'."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md
    summary: "The background's What counts list names every wait that outlives a minute with its poll spacing, but not the new batch wait, which lasts up to landing.batch_wait_min and polls from 5 seconds doubling to 30"
    fix: "In pattern/PATTERN-daemon-wakeups.md, after the parent lock wait bullet, add: '- Finalize's batch wait in `internal/landingshed/finalize_gather.go`: it polls from five seconds, doubling to thirty while the set of runs it waits for is unchanged, and ends by `landing.batch_wait_min`,'."
---

### [MEDIUM] The wait ignores its own entry's outcome

**Location:** `internal/landingshed/finalize_gather.go#gatherBatch`
**Issue:** The own entry is read once before the loop (`finalize_gather.go:259-265`).
A leader that takes the lock while the caller sleeps takes the caller's live entry into its batch (`finalize_batch.go:84-96`) and lands it, or gives it `failed` or `conflict` in bisection.
The caller sleeps on until its due runs join or the window ends, and only then finds the outcome under the lock (`actOnOutcome`).
The landing stays correct, since `landHeld` finishes it, but Done, a fixer or a conflict session starts up to the whole window late.

### [MEDIUM] An overdue sibling is due forever

**Location:** `internal/landingshed/finalize_gather.go#timeToFinalize`
**Issue:** `left - min(spent, medians[current])` never drops below the sum of the later rows' medians.
In the darn and jacquard recipes PR-Review sits right before Finalize and passes at once outside review mode, so its median is about 0.
A sibling waiting at PR-Review for the operator is then due at every poll, never joins (a GitHub landing writes no entry, `finalize_queue.go:39-41`), and every landing on the parent waits the full window for as long as the review lasts.
A run stuck on a gate slot or Drift-Await, or a dead run whose status still reads `running`, does the same.
The board entry asks the run to wait only for a sibling whose estimate falls within the window.
An estimate that cannot move past the window does not meet that.

### [MEDIUM] Siblings already at Finalize are missed

**Location:** `internal/landingshed/finalize_gather.go#timeToFinalize`
**Issue:** `timeToFinalize` reports false for a run at Finalize.
`Finalize.Call` runs the owner checks, the lock-free merge, which may wait on the parent lock to read the tip, and a conflict session before `joinQueue`.
A sibling in any of those has no entry yet, will join within minutes, and is the run most worth waiting for.
The change description justifies the exclusion by saying such a run has already joined or never joins, which `Call`'s order disproves.
Including it trades against GitHub-landing siblings at Finalize, which never join, so the choice is left to the author.

### [MEDIUM] The reader of in-flight runs has no test

**Location:** `internal/loomcli/landinggather.go#readGatherRun`
**Issue:** No test calls `gatherRuns` or `readGatherRun`, which the change description itself states.
The batch wait's whole input passes through this mapping, and a slug or branch form that differs from the queue's would turn the wait off or make it wait for runs that never join, with no test failing.

### [MEDIUM] Call's use of the wait is not pinned

**Location:** `internal/landingshed/finalize.go#Call`
**Issue:** The `gatherBatch` call and its `!front` guard in `Call` have no test.
The Finalize tests run with a zero `BatchWaitMin`, so the wait returns at once in all of them.

### [LOW] Uncovered exits of the wait and estimate

**Location:** `internal/landingshed/finalize_gather_test.go#TestGatherBatch`
**Issue:** The pause exit, the own-entry exits, the failed queue reads, the live filter of `queueHoldsFullBatch`, the `LastAt` branch of `rowVisits` and the zero-length guard of `rowMedians` each have no row that fails when they break.

### [LOW] Row visits count idle gaps

**Location:** `internal/landingshed/finalize_gather.go#rowVisits`
**Issue:** Consecutive entries of one row merge into one visit measured from the first `StartedAt` to the last verdict.
A halt resumed hours later at the same row counts those hours, although `shedengine.HistoryEntry` states the gap between entries is time no step ran (`internal/shedengine/status.go:87-88`).
Inflated medians push siblings that are due past the window.

### [LOW] Silent pause-read failure

**Location:** `internal/landingshed/finalize_gather.go#gatherBatch`
**Issue:** `if paused, err := covered(); err != nil || paused { return nil }` drops the error without the Warn that the function's doc comment promises for a failed read.

### [LOW] Role file and recipe comments omit the wait

**Location:** `contracts/orchrole/role-landing-halts.md:6`
**Issue:** These texts describe Finalize's order for the orch and for recipe readers, and still go straight from the lock-free merge to the lock queue.
The diff updated `docs/overview.md`, `doc.go` and PATTERN-landing with the new step, but not these.

### [LOW] Daemon-wakeups background does not list the wait

**Location:** `pattern/PATTERN-daemon-wakeups.md`
**Issue:** The background lists each wait that outlives a minute with its spacing, and the new wait polls for up to ten minutes by default.

## Rejected

- Merge danger door `two-way` (focus 8): the change writes no config file. A hub base file holds only tuned units, so an older binary meets the key only after an operator sets it, and the key is then refused naming its reconcile, which is the repository's standing rule for every new key. The blast radius `landing` covers what the diff can break.
- `Loosened-Check:` trailers on 3c941c32f (focus 9): they cover `intentionallyNil` entries for three new seam fields. No assertion that existed at the review base is widened, so the bullet does not apply and the trailers are harmless.
- Slug and parent-branch forms in `readGatherRun` (focus 5): `seedSlug(peer.WorktreeName)` is the form `landingDeps` gives `Deps.Slug`. The parent branch comes from the same origin record the landing's own parent is resolved from. Row names and `CurrentProducer` use the recipe's row names. The per-poll board open and per-run reads take only the locks they take elsewhere, at most once every 5 seconds. Not a defect.
- Watchers of a run at Finalize (focus 7): the wait holds no parent lock, so idle release does not apply. The step watchdog's default window is 60 minutes against the wait's default of 10, and the wait logs each change of its due set. Not a defect at the defaults.
- Pause exit going on to the lock (focus 6): the run went straight to the lock under a pause before this change too, so returning nil keeps the old path; only the silent error, F8, is kept. Cancellation and Sleep errors end the call through `cancelErr` and `fail` like the other Finalize waits.
- Scope: every change traces to a goal point of the board entry or is forced by one (code-scope lens); no unrequested scope.
- code-tests NIT (poll spacing reset, own slug excluded, non-context Sleep error): the production `sleepContext` returns only the context's error, and the reset and own-slug filter are single expressions the F6 rows' neighbours exercise; too small to keep.
