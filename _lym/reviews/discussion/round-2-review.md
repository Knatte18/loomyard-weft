---
verdict: BLOCKING
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:201
    summary: "D6 has the dobby's resume pass set Parked aside while lym batten run does not, but the dobby drives every pass by spawning lym batten run <slug> as a child process (spawnPass, internal/beamcli/dobbydeps.go:1138), which judges with runAside = Aside{ShedPause: true} (internal/battencli/arm.go:629); the resumed parked run is refused in that child, never reaches D3's merge or D5 step 3, the only places its park mark clears with nothing pending, and stays parked for good"
    fix: "In D6's runfsm.Aside bullet (line 201-203) and its resume bullet (line 232), name the channel the resume pass uses: the dobby spawns lym batten run <slug> with a new hidden flag beside the hidden --continue-pass and --no-reopen (fields continuePass and noReopen in internal/battencli/cli.go), for example --resume-parked. That flag sets runfsm.Aside.Park in batten's own act check (runAside's use in internal/battencli/arm.go) and is carried into the inner loom verb's act check (refuseRestart and hubRunVerdict in internal/loomcli/ownercheck.go). State its bound: it sets aside Parked alone; it is admitted only when the parent's dobby state names the run as one it drives, as --continue-pass's check in internal/battencli/arm.go reads dobbyengine.ReadState; a row that still finds a dependency pending yields and re-parks. A hand lym batten run without the flag stays refused with D6's way forward. Add a D6 Tier1 criterion: the dobby's flagged resume pass of a parked run with nothing pending reaches D5 step 3 (and D3's merge at Ahead-Await), and the same run without the flag is refused naming its way forward. Unverified: how the batten pass hands the flag to the inner lym loom start or resume, which the handler did not trace."
  - id: F2
    carries: F1
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:146
    summary: "D5 step 3's fast-forward premise is pinned by the merge flags in the source alone, not by the test that observes the result, and it fails when B's fork point holds a local-parent commit its upstream lacks: parentMergeTip takes the upstream tip (internal/landingshed/parentalign.go:258-273), the refusal 'a commit its parent lacks' passes, the merge-in is a real merge and HEAD is no longer the merged tip, so step 4's and D3's capture are refused by CheckMainCapture's HEAD check; step 4 also treats the capture as a call that ends, though Drift-Baseline starts it as a detached child under the capture lock (internal/driftengine/baseline.go:42-46), so a re-entry that 're-runs the capture' meets the held lock"
    fix: "1) In the Constraint fact on internal/fabricengine/merge.go and internal/gitrepo/merge.go, cite the pin: the row 'a fast-forward moves HEAD and stages nothing' of internal/gitrepo/merge_integration_test.go, with its merge.ff=false row. 2) In D5 step 3, key the refusal on B's HEAD not being an ancestor of the tip parentMergeTip returns, not on 'a commit its parent lacks'; name that Stuck's way forward (unverified: the verb that pushes an owed landing tip of the parent, which the handler did not read; name it from the owed push's own record as fabricengine.FailedPushWayForward words it, then lym loom resume), and add it to the Constraints' PATTERN-refusal-way-forward list and to the D5 table-driven Stuck criterion. 3) In D5 step 4, state that the row starts the capture as Drift-Baseline does, leaving a capture that holds the lock running, and waits for it to end as Drift-Await's awaitCaptureEnd does before it reads the capture record; a re-entry that finds a capture holding the lock waits on it instead of starting another."
  - id: F3
    carries: F25
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:240
    summary: "D6's bound that parked runs never outnumber the run places breaks within one start pass: with beam.max_runs N and N-1 parked runs carrying ahead_of and holding no slot (slotsTaken, internal/dobbyengine/starts.go:323-331), the pass counts N-1 below N and may start N plan-ahead Bs, none of which carries ahead_of until Ahead-Check's verdict, so up to 2N-1 runs end parked with their pairs on disk"
    fix: "In D6's Bound (lines 240-242), count against beam.max_runs the dobby's runs whose entry carries ahead_of or whose entry's boardengine.Dependencies.Pending lists a dependency, which covers a plan-ahead start that has not reached Ahead-Check's verdict, and count each plan-ahead start the same pass admits before the next; extend the D1 criterion's last held case to a dobby whose plan-ahead starts without ahead_of fill the count."
prior:
  - id: F1
    status: open
    answer: "D5 step 4 and the Constraints now admit the capture at Dependency-Await and read the merged tip as branch point, but the fast-forward fact still cites only the merge flags, not the test that pins the result, and the premise breaks on a local-parent fork point; carried as F2."
  - id: F2
    status: open
    answer: "Parked's order, Act's answer and Aside.Park are stated, but the dobby's resume pass is a lym batten run child that D6 says does not set Parked aside; carried as F1."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
    answer: "Settled by the added entry 'The bare 'Not for now' bullet cuts nothing' and by 'The entry's 'Not for now' bullet cuts nothing'. Both order the writer to drop the second Open risks bullet, and the second orders Q11 in the support log to read settled; the record still holds that bullet at lines 376-378 and Q11 still reads Open, so the writer drops and corrects them as those entries say."
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: open
    answer: "The count now reads ahead_of, but ahead_of is written only at Ahead-Check's verdict, after the start, so one start pass still overshoots; carried as F3."
  - id: F26
    status: resolved
---

### [BLOCKING] The dobby's resume pass cannot set Parked aside

**Location:** `_lym/discussion/decision-record.md:201`

**Issue:** D6 says the dobby's resume pass sets `Parked` aside, and that `lym batten run` and `lym loom resume` do not.
The dobby has no pass of its own, though.
`spawnPass` (`internal/beamcli/dobbydeps.go:1134-1150`) runs `lym batten run <slug>`, with `--continue-pass` or `--no-reopen` at most, as a detached child.
That child judges the run through `runAside`, which is `Aside{ShedPause: true}` (`internal/battencli/arm.go:629`).
So the resume pass reads the run as `Parked`, gets `runfsm.Act`'s wait and stops before the row runs.
The park mark clears only at D3's merge, D5 step 3, a goto, a cancel or discard, and Ahead-Check's entry.
No pass reaches any of them, so a parked run never resumes once its dependencies land.
This carries prior F2: the fix stated an aside, and the record names no channel that delivers it to the process that judges.
The walkthrough and bound-breaker lenses and the handler reached it independently.

### [MEDIUM] The fast-forward premise is unpinned and breaks on a local-parent fork point; the re-capture's detached child is unhandled

**Location:** `_lym/discussion/decision-record.md:146`

**Issue:** The Constraint fact cites `internal/gitrepo/merge.go` for `--ff --no-commit`.
That shows the flags, not the observed result.
The pin exists in `internal/gitrepo/merge_integration_test.go`, whose row "a fast-forward moves HEAD and stages nothing" and whose `merge.ff=false` row observe it, and the record does not cite them.
The premise itself breaks when B forked from a local parent that was ahead of its upstream by an owed landing tip.
`parentMergeTip` then returns the upstream tip, B's HEAD is no ancestor of it, and the merge-in makes a real merge.
Step 3's refusal is keyed on "a commit its parent lacks", so it passes, since the local parent holds the commit.
HEAD then sits on a merge commit, and `CheckMainCapture`'s HEAD check (`internal/driftengine/checkmain.go:36-38`) refuses D5 step 4's and D3's capture.
Step 4 also has the capture "end the row Stuck" on failure and "re-run" on re-entry.
But a main capture is a detached child that Drift-Baseline leaves running under the capture lock (`internal/driftengine/baseline.go:42-46`).
A re-entry during a running capture therefore meets the held lock.
This carries prior F1, whose fix asked for the fast-forward to be pinned by its test or command output.

### [LOW] One start pass can overshoot the plan-ahead bound

**Location:** `_lym/discussion/decision-record.md:240`

**Issue:** The plan-ahead start counts the dobby's runs whose entry carries `ahead_of`.
Ahead-Check writes `ahead_of` only with its verdict (line 82), which comes after the start.
Runs started in the same pass, or still before Ahead-Check, are not counted.
With `beam.max_runs` N and N-1 parked runs, one pass may admit N plan-ahead starts, and up to 2N-1 runs end parked.
This carries prior F25.

## Rejected

- Walkthrough's F2 (BLOCKING): it claims an uncommitted park-mark clear in `_lym/loom/plan-ahead.json` leaves the tree dirty, so the merge refuses it. The claim is wrong. The merge's dirt guard `pairDirtyReason` reads only the warp checkout ("The weft side is not evaluated", `internal/fabricengine/mergeguards.go:103-118`), and the plan-ahead record sits on the records side. Bound-breaker reached the same reading.

## Below the incremental bar

This round is incremental, so a new finding must be BLOCKING.
Each item below is real but below that bar; it is recorded here for the writer and the parent, not as a finding.

- Interactions F-A (D2's Bound with D5 step 4): a goto from a Dependency-Await past step 3 back to Ahead-Check removes the plan-ahead record whole, and with it the merged tip that D5 step 4 reads as the branch point. With the local parent behind origin, Drift-Baseline's capture is then refused, and `lym drift defer` is its only way forward.
- Interactions F-B (D6's goto clause, line 210): a goto to Plan-Write from D7's fixer-failure Stuck marks the record merged and settled, but it does not set the merge record's aligned tip as D5 step 7 does. Parent-Align then reads A's whole landing from the fork point.
- Walkthrough F3 (D5 step 1 against D6, line 229): a dependency added to `depends_on` while no plan-ahead record exists, or after the record is settled, is not waited on. That contradicts D6's "waited on like any other". Today's runs are not held for a dependency added mid-run either.
- Bound-breaker 5 (D7 Bound, line 284): "one broad entry cannot pass a large change under it" overstates the cap. A card-less entry counts as one card, and the cards an entry names are the fixer's own claim.
- Existing-paths F1 (D5 step 7, D3): the merge record lives under the never-tracked `.lym/loom`, so the aligned-tip write is never committed. A pair re-created from origin reads no aligned tip. Parent-Align has the same property today.

## Focus verdicts

- Drift capture at Dependency-Await and Drift-Baseline after D3: admitted by D5 step 4's change to `CheckMainCapture` and the branch point. The fast-forward is pinned only by the source flags (F2).
- D5 re-entry: the step marks skip the merge, fixer and recording on re-entry, and Plan-Bouncer's `removeSettledAmendment` lets step 1 pass after the ring. The capture re-run on re-entry is unhandled (F2).
- D5 step 3 and D7 stops: the row runs the merge alone, and the fixer attempts are keyed on the row's name through `FixerAttemptsPath`. Each new Stuck names a way forward and has a criterion, except the fork-point case (F2).
- D5 step 8 and D7: the `on_reroute` edge to Plan-Burler-Review is bounded by `rerouteCap` per row. Entries are recorded under the new `ahead-align` label. A gate finding with no card is covered through the report check. Not a defect.
- D6 parked state: its order, Act's answer and the mark's lifecycle are stated. The dobby's resume cannot reach the row (F1).
- D6 and D9 readers and writers: a machine with no pair reads the mark through a new fabric read beside `OriginRunStatus`, and `ahead_of` joins `replayFields` through its own setter. Not a defect.
- D2: a yield ends the pass with `ExitYield`, the wait is bounded by `tapestry.plan_ahead.snapshot_wait_min`, the record is JSON through `state.UpdateJSON`, and the defaults are stated. Not a defect.
- D6 resume and D10: the wait follows Pending over B's current `depends_on`. The glossary line tells a parked run from a parked driver (`internal/loomcli/resume.go`). Not a defect.
