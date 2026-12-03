---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/timingwaits.go:129
    summary: A Weaver batch's batch_waiting wait closes at the end of the resumed attempt, not at its resume, so the whole re-entered attempt's active work counts as a wait.
    fix: "In readBatchWaits, close a wait opened by a commit of weaverengine.StateRel() at the earlier of the file's next commit and the resume that copy records. Read the resume from the next commit's copy: the earliest `beganAt` of an entry of its top-level `attempts` list whose `batch` is the waiting batch's number and whose `beganAt` is after the wait's open. Those keys are weaverengine.AttemptState's `batch` and `beganAt` JSON keys. Decode them through a read-only parser of committed bytes, beside runplan.ParseState: for example an exported weaverengine function returning each attempt's batch and BeganAt, so reportengine declares no part of Weaver's format. Keep webster's close at the next commit, because begin-batch and recover-batch each commit `_lym` when they spawn (internal/webstercli/beginbatch.go:230, recoverbatch.go:347). Extend the batch-waiting row of TestComputeTiming in internal/reportengine/timing_test.go with a Weaver state committed waiting, then a later commit whose copy holds an attempt of that batch with `beganAt` before the commit. Assert the wait ends at that `beganAt`, a literal. Unverified: that no other code path commits _lym/weaver between Weaver's re-entry save (internal/weaverengine/run.go:449-453) and the attempt's end. The verify gate's CommitRecords (internal/weaverengine/verify.go:73) was not read."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius says `report`, but dobby's row-overrun stall bound reads these phase medians through RowPhase, so the change also moves when dobby flags a Weave, Code, Drift or Describe row as stalled."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the `**Blast radius:**` line to `**Blast radius:** dobby`. dobby's overrunBound (internal/dobbyengine/runstall.go:260-273) bounds a row at overrunFactor times the median of the phase reportengine.RowPhase maps it to, read from ComputeTiming via internal/beamcli/dobbydeps.go:1187. The diff narrows the webster median and moves Describe, Code-* and Drift-Verify/Recheck to other medians. Add one sentence under `## What changes` saying so."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/timingwaits.go:101
    summary: Skipping the history walk when the tip lacks a state file drops waits that earlier commits of the run recorded, as after a PR rework moves webster's directory away and the next generation runs Weaver.
    fix: "In readBatchWaits, drop the FileAtRevision check at tip.Commit for each rel and walk records.Log with PathPrefix rel unconditionally. A rel no commit since the seed stamp changes returns no commits, so no wait opens. Update the doc comment's sentence `A state file the tip lacks holds none.` and the matching `## Design decisions` bullet in _lym/landing/summary.md. Unverified: what records.Log costs for a path no commit touches. gitrepo's Log implementation was not read."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/weaverengine/active.go:172
    summary: "weaverengine's private websterStateRel still builds Webster's state path a second way, from websterengine.DirRel() and Weaver's own stateFileName, now that websterengine.StateRel names it."
    fix: Delete websterStateRel and its doc comment at internal/weaverengine/active.go:172-175, and replace each call of websterStateRel() in that file with websterengine.StateRel(). weaverengine already imports websterengine there.
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: internal/reportengine/timing.go:36
    summary: "PhaseReview's doc comment names only the Code review and Drift rows, but the hardener table also counts its Harden-Bouncer and Harden-Burler rows under review."
    fix: "Reword the comment above PhaseReview in internal/reportengine/timing.go to: `// PhaseReview reviews a run's committed diff: its Code review or Harden rows, and its Drift rows after the change.`"
---

### [BLOCKING] A Weaver batch's wait runs through its resumed attempt

**Location:** `internal/reportengine/timingwaits.go:129`

**Issue:** `readBatchWaits` closes a wait at the next commit that changes the state file.
That close fits Webster: its begin-batch and recover-batch commit `_lym` when they spawn the resumed batch.
Weaver commits `_lym/weaver/state.json` only in these places:
- at an attempt's end (`internal/weaverengine/record.go:135`);
- for a batch recorded done (`resume.go:522`);
- at the run's end (`run.go:797`).

On re-entry, `run.go:449-453` clears the batch's `waiting` status and saves the file without committing it.
So the commit after a waiting copy is the resumed attempt's `endAttempt` commit.
The stretch from the resume to that attempt's end, which is active implementer work, lands under `batch_waiting` and comes out of active seconds.
`halt` is credited first while the run is stopped, so `batch_waiting` adds only that wrongly counted attempt time.
This defect reverses the very error the task asks to fix.
The new test row closes only Webster's wait at a next commit, so it does not catch the Weaver case.

### [MEDIUM] The merge-danger blast radius leaves out dobby's stall bound

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** `internal/beamcli/dobbydeps.go:1187` feeds `ComputeTiming`'s phase medians to dobby.
`overrunBound` (`internal/dobbyengine/runstall.go:260-273`) bounds each row by the median of the phase `reportengine.RowPhase` maps it to.
With the split, the bound shrinks for Weave and changes for Describe, the Code rows and the Drift-Verify and Drift-Recheck rows.
Those rows used to share the wide webster median.
A row-overrun stall can therefore fire earlier after this lands, which the word `report` does not cover.

### [LOW] A tip without the state file drops the run's earlier batch waits

**Location:** `internal/reportengine/timingwaits.go:101`

**Issue:** A rework archives Webster's run directory (`internal/loomcli/runrecords.go:21`).
If the generation after it runs Weaver, the tip holds no `_lym/webster/state.json`, and every wait the first generation recorded is skipped.
The doc comment states the choice, but the waits are real and the walk would bound itself.

### [LOW] Webster's state path has a second derivation in weaverengine

**Location:** `internal/weaverengine/active.go:172`

**Issue:** The diff adds `websterengine.StateRel` as the name of Webster's state path.
`weaverengine`'s private `websterStateRel` still joins `websterengine.DirRel()` with Weaver's own `stateFileName`.
That leaves a second derivation of a path that can go stale, against `PATTERN-code-conventions`' one-named-source rule.

### [NIT] PhaseReview's comment leaves out the hardener's rows

**Location:** `internal/reportengine/timing.go:36`

**Issue:** `hardenerPhases` maps Harden-Bouncer, Harden-Burler-Review and Harden-Burler-Fix to `PhaseReview` (`internal/reportengine/timingspans.go:114-116`).
The new comment names only the Code review and Drift rows.

## Rejected

- code-correctness finding 2: an unparsed `startedAt` leaves the walk unbounded. That opens a wait only if a copy from before the run holds a batch still waiting. The copies a pair branch inherits come from landed runs, whose batches ended terminal, so the case has no reachable input.

## Focus departures

None. Each focus entry was driven.
- **Wait boundaries:** see F1 and F3.
- **History-walk inputs:** `StateRel` paths are bare tree paths, as every other reportengine reader of the records tree uses. `Since` with `FirstParent` stops at the first commit before the seed stamp, which is safe for a run's own chain.
- **Wait consumers:** all derive from `timingWaitKinds`.
- **Phase rows:** every tapestry and jacquard row after Weave is mapped, and the darn and hardener tables are unchanged. `describe` reaches consumers through `timingPhases` and `recipePhases`, and dobby through `RowPhase` (F2).
- **Repository rules and docs:** see F4 and F5. The seam-test imports are added, and no spec or contract names the phases or wait kinds.
