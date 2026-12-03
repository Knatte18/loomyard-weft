```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input.

**Per function or branch: the case I ran, and whether it is correct**

- **`readBatchWaits`, `startedAt` parse**
  - Valid RFC3339 stamp: `since` is set and the walk is bounded. Correct.
  - Empty or unparsable stamp: `since` stays zero, so the walk covers the whole first-parent history. That history includes copies of the file from before the run, which can open a wait the run's first state commit closes. `clipWaits` (`timingspans.go:406`) clips it to the span, but the stretch from the span's open to that commit is still credited as wait. Wrong only when the seed has no stamp: LOW, below.
- **`readBatchWaits`, file check at the tip**
  - Path absent: `continue`, no wait. Correct as documented.
  - Other read error: wrapped and returned. Correct.
  - Tip lacks the file but earlier commits held it, as after a PR rework moves the webster dir away (`loomcli/runrecords.go`) and the next generation runs weaver: every earlier wait is dropped. The doc comment states this choice. LOW, below.
- **`Log` failure:** wrapped and returned. Correct.
- **Commit loop, one waiting commit with nothing after it:** `open=true`, and `runWaits` runs it to `end`, the span's close (the snapshot for a run in flight). Correct.
- **Commit loop, waiting commit followed by a non-waiting one:** closes at the next commit's time. Correct for webster: the parent's answer is followed by begin-batch or recover-batch, each of which commits `_lym` at spawn (`webstercli/beginbatch.go:230`, `recoverbatch.go:347`).
- **Commit loop, waiting commit followed by another waiting one:** two adjacent waits, merged by `unionIntervals`. Correct.
- **Commit loop, a commit that deletes the file:** `ErrPathNotAtRevision`, `continue`; the previous wait closes at the deletion's time. Correct.
- **Commit loop, a copy that does not decode (`{bad`):** a finding, no wait, and the previous wait closes at its time. Correct.
- **Commit loop, file holding `null` or `{}`:** `ParseState` gives an empty state, no batches, no wait. Correct.
- **Commit loop, empty file:** decode error, finding. Correct.
- **`ParseState` on weaver and webster copies:** both embed `runplan.State` inline (`websterengine/state.go:83`, `weaverengine/state.go:30`), so `batches` sits at the top level and decodes. Correct.
- **`holdsWaitingBatch`:** nil map gives false; a nil batch pointer is handled inside `WaitsOnParent`. Correct.
- **`BatchState.WaitsOnParent`, and `waitsOnParent` delegating to it:** nil `b` gives false; terminal or non-waiting status gives false. Same behaviour as before the change. Correct.
- **`runWaits`, batch waits:** an open wait gets `end`, a closed one gets `to`; the result is clipped to the span and netted, with `batch_waiting` credited after `halt` and `escalation`. Correct.
- **`ComputeTiming` and `selectPairRuns` call sites:** errors returned, findings appended. Correct.
- **Wait closure for a weaver batch: wrong, BLOCKING (below).**

**Findings**

1. **BLOCKING, design.** `internal/reportengine/timingwaits.go:129-131`: a weaver batch's wait closes at the end of the resumed attempt, not when the attempt resumes, so a whole attempt's active work counts as `batch_waiting`.
   - Weaver commits its state file only at an attempt's end (`weaverengine/record.go:135`), at a batch recorded done without a spawn (`resume.go:522`) and at the run's end (`run.go:797`).
   - On re-entry, `run.go:449-453` clears the `waiting` status and saves the state without committing it.
   - So the next commit of `_lym/weaver/state.json` after the waiting commit is the resumed attempt's `endAttempt` commit, and the wait runs through the re-entered attempt.
   - The `halt` kind is credited first while the run is stopped; everything after the resume up to the attempt's end still lands under `batch_waiting` and comes out of active time.
   - The test row covers only webster's closure (`timing_test.go:222-225`) and weaver's open-to-snapshot case.
2. **LOW, design.** `internal/reportengine/timingwaits.go:95-98`: with no parsable `startedAt`, `Since` stays zero and the first-parent walk reads copies of the file from before the run. A copy recorded waiting then opens a wait that the run's first state commit closes, and after clipping the time from the span's open to that commit counts as `batch_waiting`.
3. **LOW, design.** `internal/reportengine/timingwaits.go:101-104`: skipping the walk when the tip lacks the file drops waits that earlier commits in the run recorded. The case is a PR rework that archives webster's dir (`loomcli/runrecords.go:21`) followed by a generation run by weaver, or a run whose record was archived and not recreated.

**Tool calls**
1. `grep` of the `runplan.State` embedding, weaver's terminal marking and the wait clipping: my context lacked the State struct embedding and `timeRun`'s use of `clipWaits`.
2. `sed` of `weaverengine/record.go:190-215` and `run.go:440-460`: my context lacked how weaver clears a waiting status on re-entry.
3. `sed` of `weaverengine/resume.go:490-525` and a grep of its functions: to see whether resuming commits the state.
4. `sed` of `weaverengine/run.go:785-800` and a grep of every `CommitRecords` site: to confirm weaver's full set of state commit points.

I created no throwaway repositories.
