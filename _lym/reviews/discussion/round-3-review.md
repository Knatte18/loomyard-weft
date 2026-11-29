---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:250
    summary: "A resumed run still carries its committed park mark until the row clears it, and D6's --resume-parked sets Parked aside only in the batten pass and the inner lym loom start; the dobby still judges the run Parked, so by D6 it ends the processes, session and window it just started and counts the run against no slot"
    fix: "In D6, define the interval from the resume pass's spawn to the committed clear of the park mark. State that the dobby ends a parked run's processes, reed session and window only while boardengine.Dependencies.Pending over the run's current depends_on lists a dependency, and that a parked run with nothing pending whose resume pass is in flight or whose driver is at work takes a slot under beam.max_runs and gets no second resume. State too how the resume pass gets past batten's respawn limit: Run-Shed spawns lym loom start for a driverless running child only while its respawn count is below respawnCap, and the count resets only on a write of the child's status file (internal/battenshed/innerrun.go), which a yield or a park never makes, so a --resume-parked pass must spawn whatever that count says. Add a D6 criterion naming each tier: a dobby tick between the resume pass and the row's clear ends nothing and counts the run, with more parked runs ready than free slots resuming only as many as are free, and a parked run resumed after several parks with no status write between still gets its lym loom start."
  - id: F2
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:163
    summary: "D5 step 4 starts the capture as a detached child, but that child re-checks its precondition with its own branch point, the merge base with the local parent (gitFacts in internal/driftcli/wiring.go, used by checkMainCapture in internal/driftcli/cli.go), which D5 leaves unchanged; with the local parent behind origin the re-capture and D3's Drift-Baseline capture are refused, and the halt's own ways forward (lym drift capture, lym drift defer) are refused at Dependency-Await"
    fix: "1) In D5 step 4 and the checkmain.go Fact in Constraints, name every reader of the capture's branch point: gitFacts in internal/driftcli/wiring.go (the detached child and lym drift capture) as well as internal/loomcli/driftwiring.go, both taking one rule. The merge record's merged tip is a candidate source: step 3 writes it before step 4, and it survives Ahead-Check's removal of the plan-ahead record on a goto back, where the record-held tip does not (unverified: whether internal/driftcli may import internal/landingshed under the seam tests). Add to the D5 and D3 criteria that the capture passes through the detached child, not only the in-process path, with the local parent behind origin. 2) In D5 step 4, state the ways forward of a capture Stuck at Dependency-Await: CheckMainCapture admits no lym drift capture at a blocked Dependency-Await, and deferAdmitted (internal/driftengine/verbs.go) admits no lym drift defer there, while FailedCaptureError names both. Either admit both verbs at a blocked Dependency-Await or word the Stuck with steps that work there, and say that a recorded scope of off or deferred skips the re-capture."
  - id: F3
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:219
    summary: "The new --resume-parked refusal and the hand-run refusal name lym loom goto as a way forward for a parked run, but a parked run's shed state is running and shedengine.Goto refuses a running run (internal/shedengine/goto.go); its own way forward, pause --after the row then step, never fires because the row yields"
    fix: "In D6, state how a goto moves a parked run: the goto request gains an admission, told by the recipe owner as its Guard is, that lets shedengine.Goto move a running run whose committed record holds a park mark, under the run lock. Clear the park mark only once the move is written (the GotoAdmitted hook of shedverbs.Spec runs then), not before it as the clear-paths list says, so a refused goto leaves the run parked. State that the move leaves the shed state paused, as every goto does, and correct the D6 criterion that expects the run judged Running after the goto. Add shedengine's running refusal to the Constraints facts."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
---

### [BLOCKING] The dobby closes the run it has just resumed

**Location:** `_lym/discussion/decision-record.md:250`

**Issue:** The resume spawns the pass with `--resume-parked`, which sets `Parked` aside in two act checks.
The park mark stays committed until the row reaches D3's merge or D5 step 3,
after the driver has launched, and step 3's commit may follow a fetch and a merge.
The dobby's run view judges with an empty aside (`internal/battencli/dobbyreads.go`).
So every tick in that interval reads `Parked`,
and D6 says the dobby then ends the run's processes, reed session and Konsole window.
The run also holds no slot there, so "under the same `beam.max_runs` count" does not bound the resumes.
A resume cut short writes no child status, so repeats reach batten's respawn limit of 3,
after which Run-Shed spawns no `lym loom start`.

### [BLOCKING] The detached capture child keeps the old branch point

**Location:** `_lym/discussion/decision-record.md:163`

**Issue:** D5 changes the branch point in `internal/loomcli/driftwiring.go` alone.
There it serves the row's precheck and the in-process capture.
The detached child is `lym drift capture-child`, wired by `internal/driftcli`.
Its `gitFacts` returns `fabric.MergeBase(origin.ParentBranch)`.
After the fast-forward to the upstream tip, a lagging local parent makes that differ from HEAD,
so `CheckMainCapture` refuses the child under the capture lock.
D3's claim that Drift-Baseline's capture passes fails the same way.
The Stuck that follows carries ways forward that the drift verbs refuse at this row (PATTERN-refusal-way-forward).

### [BLOCKING] A parked run cannot be moved by goto

**Location:** `_lym/discussion/decision-record.md:219`

**Issue:** `shedengine.Goto` returns a refusal for `StateRunning` before any guard runs,
and loom adds no pre-goto hook that changes the state.
Setting `Park` aside in an act check does not reach it.
The record offers goto as the parent's way out of a park, in D6's refusal and in D6's Bound,
and the clear-paths list has the goto clear the mark before it moves the run.
A refused goto would then leave an unparked running run that the dobby drives again.
This breaks PATTERN-refusal-way-forward.

## Focus verdicts

- D6 resume: the record names the channel (`--resume-parked`, batten's act check, `childStartArgs`, `refuseRestart`),
  the aside's limit to `Parked`, the dobby-state admission and a criterion for flagged and unflagged runs.
  The channel does not hold against the dobby's own close rule (F1).
  The admission does not tell the dobby from a hand call (below the bar).
- D5 step 3: the fast-forward is pinned by the named rows of `internal/gitrepo/merge_integration_test.go`, which exist.
  The ancestor check catches the local-parent fork point, and each Stuck names a way forward and has a criterion.
  One half of one way forward is a detour (below the bar).
- D5 step 4, re-capture: the wait and the re-entry over a held lock are stated and have a criterion.
  The child's branch point is wrong (F2).
- D6 bound on parked runs: the count covers same-pass starts and those before Ahead-Check, and a D1 criterion holds it.
  Not a defect.
  The resume side of `beam.max_runs` is F1.
- "Not for now": the two files do not agree with the added entries.
  See the third item below.

## Below the incremental bar

This round is incremental, so a new finding must be BLOCKING and sit on a changed hunk.
The items below fail one of the two.
The first two are BLOCKING in weight but sit on unchanged text, so the writer and the parent should read them.

- BLOCKING weight, D2's yield (record lines 70-73): nothing re-calls a yielded loom row for long.
  A yield writes no status file, and batten's Run-Shed respawns a driverless running child at most 3 times
  with no status write between (`respawnCap`, `internal/battenshed/innerrun.go`).
  The `tapestry.plan_ahead.snapshot_wait_min` wait of 60 minutes is therefore never reached,
  and the dobby reports a dead driver.
  The LLM driver stencil also gives no instruction for a running stop with `continue: false`.
  Round 2 read this as not a defect.
- BLOCKING weight, D5 step 8 (record lines 183-184): on gate findings with no amendment,
  the offered goto to Plan-Burler-Review is refused.
  `settledSegmentGuard` (`internal/loomcli/settledguard.go`) refuses it while Plan-Bouncer's approval is live
  and no unjudged amendment record exists.
- MEDIUM, consistency: the arbiter's added entry orders the second Open risks bullet deleted
  and the support log's Q11 read as settled.
  Both still stand (record lines 399-401, support log line 124), and so does the Turn 1 line about the parent.
  Round 2 resolved its F21 on the expectation that the writer would do this.
- MEDIUM, D5 steps 2 and 3: a dependency added to `depends_on` after the merged tip mark is set parks the run at step 2.
  The re-entry then skips step 3, the only clear of the park mark on that path, and never merges that dependency.
- MEDIUM, D6 admission (record lines 217-218): the dobby state names every run the dobby holds, parked ones included,
  so a hand `lym loom start --resume-parked` is admitted.
  The criterion that such a hand start is refused cannot be met by that check.
- LOW, D5 step 3: "or move them off it" does not clear the refusal by itself, since B's HEAD still holds the commit.
  The next resume reports it as a commit on B's branch that the local parent lacks.
  A rebased push of a diverged parent leaves the same state.
- LOW, D2 against D1: Ahead-Check reads neither `beam.plan_ahead` nor whether the run still needed its Discussion,
  so a dependency added mid-run can be planned ahead of with the setting off.
