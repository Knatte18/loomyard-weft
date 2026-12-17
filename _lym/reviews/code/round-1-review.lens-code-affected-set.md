```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set per change**

1. **`ClassifyHalt` gains a `deliberate` parameter.**
   - Callers are `halt.go` and `anomaly_test.go`: covered.
2. **New anomaly kind `deliberate-stop`.**
   - `haltnote` render and parse pass it through: covered.
   - `reportengine/stops.go` uses the note's anomaly as the stop class, so it shows as its own class: covered.
   - The report's `Failures` counts still include it: **not covered (F2)**.
   - `docs/overview.md:1810` and the friction reflection stencil name no kinds: no change needed.
   - `loomcli/doc.go`: covered.
3. **New cause `loop-ended-by-lym`.**
   - `interruptedError`, the `AfterInterrupt` hook and the status error: the cause reaches all three. The way-forward text is unchanged: **not covered (F1)**.
   - Batten arms no `AfterInterrupt` hook, so it has nothing to classify.
4. **New loop key `deliberate_stop`.**
   - `shedverbs/doc.go` and `loopenvelope.go`: covered.
   - The closed-key helper `assertLoopKeys` is not called on a deliberate stop, so nothing breaks.
   - The `shedcli` test checks key presence only: unaffected.
   - The `sheddriver` decoder and rules, `arbiterstop`, and the driver and tackler stencils: **not covered (F1)**.
5. **The signal mark's text.**
   - Readers are `loopExitEvidence` and `loopEndedByLym`: covered.
   - The unix integration test and the `loop_test.go` table: covered.
   - One `loopwait_test.go` row keeps the old text: **F4**.
   - I found no reader outside `shedverbs`.
6. **The `.end` notice file and its lock.**
   - `list` filters on `.json`, and `Owners` reads directories only. The `detachfront` test counts owner directories, not files. All unaffected.
   - The leaf import set is unchanged.
   - `runproc/doc.go`: changed, but misordered: **F3**.
   - `PATTERN-child-processes` and `docs/overview.md:412` say "one file per process" of records. That is still true of records, so it is no finding.
7. **`LoopSpec.EndedBy`.**
   - Both production arming sites, loom and batten, set it: covered.
8. **`battenLoopSpec` moved to `looparm.go`.**
   - Its callers are in the same package. The ratchet entry of 1122 matches the file's line count, as `PATTERN-file-length` requires: covered.
9. **PATTERN entries, declared changes and commit trailers.**
   - My directive renders no declared PATTERN changes. No `Pattern-Departure:` trailer is present, and I found none needed. Both main commits carry `Root-Cause:`.

**Findings**

**F1. MEDIUM, design. `internal/sheddriver/driverules.go:337` (cause at `internal/shedverbs/loopwait.go`, `deadLoopStop`/`loopExitStop`)**
- **Summary:** No driver reads `deliberate_stop`, so a deliberate stop under the reinvoke policy is still re-stepped. The diff's claim that "no driver restarts it" is false there.
- **Evidence:**
  - The envelope keeps `kind: interrupted`. The decoder at `driverules.go:90-115` has no `deliberate_stop` field.
  - The rule at `driverules.go:337` re-steps any `KindInterrupted` stop with `InterruptPolicyReinvoke` under the repair cap. It does not look at the failed state.
  - `battenInterruptPolicy` in `internal/battencli/arm.go` returns that policy for Run-Shed.
  - `shed-template-driver.md:80` ("`interrupted`: spawn the one fork below") and `shed-template-tackler.md:47` ("usually `resume`") treat the stop the same way.
  - `interruptedError` (`loopenvelope.go:99-103`) still tells the reader of a deliberate stop to "re-run lym shed step … --until-stop".
  - The contradicted claims are in `shedverbs/doc.go:117-118`, `loomcli/doc.go:14` and the change description.
- **Bound:** It needs a driver that is alive to read the stop. A full `End` of the owner normally ends the driver too. I did not drive this case.
- **Fix:** Decode the flag and hand back ahead of the reinvoke rule, or narrow the claims to the handback policy.

**F2. LOW, consistency. `internal/reportengine/stops.go:205-210`**
- **Summary:** The run report still counts a deliberate stop in its failure tally, although the goal asks that it is not reported as a failure.
- **Evidence:** `noteStop` sets `Failure` for every halt note, and `readStops` increments `Failures[stop.Failure]` for each. A deliberate stop therefore adds `<producer>: loop-ended-by-lym`, which `weeks.go:220` also reads. Awaiting stops are already left out, as `doc.go:76` says ("an awaiting stop and no failure").
- **Fix:** Leave `Failure` empty for `loomengine.AnomalyDeliberateStop`.

**F3. LOW, consistency. `internal/runproc/doc.go:40-46`**
- **Summary:** The inserted notice paragraph splits the description of `End`'s sequence, so the next sentence gets the wrong subject.
- **Evidence:** The text now reads "List prunes a notice with its record, and Remove removes it. It then sends SIGTERM to each recorded leader's group…". "It" no longer refers to `End`.
- **Fix:** Move the sentences about reading and pruning the notice after the sequence.

**F4. NIT, consistency. `internal/shedverbs/loopwait_test.go:656,660`**
- **Summary:** The `LoopExitMarksAndStderr_OnlyTheDeadLoopsLines` row still uses the mark "received signal terminated and ends without an envelope". `recordTerminatingSignals` no longer writes that form, since a sender clause is always present.
- **Fix:** Use the outside-sender mark in the fixture and the expected cause.

**Tool calls**
1. `internal/reportengine/stops.go` and a grep of its `doc.go`: the anomaly's consumer, which the manifest only listed.
2. Greps of `docs/overview.md`, `docs` and `contracts`: descriptions of records, halts and interrupted stops, not yet searched.
3. The "Run process owner" section of `PATTERN-child-processes`, plus other readers of the record directory, loop keys and marks: my context held only matching lines.
4. Readers and descriptions of the loop object's keys, batten's interrupt policy body and the `reportengine` doc: not in context.
5. The `assertLoopKeys` helper, the old mark fixture, the status spec's loop keys and the uses of `Failures`: not in context.

I created no throwaway repositories.
