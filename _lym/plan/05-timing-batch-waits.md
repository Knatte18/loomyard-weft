# Card 5 — timing-batch-waits

**Create:**
- `plan:internal/runplan#ParseState` -> `func ParseState(data []byte) (State, error)`
- `plan:internal/websterengine#StateRel` -> `func StateRel() string`
- `plan:internal/reportengine#WaitBatch` -> `const WaitBatch = "batch_waiting"`
- `plan:internal/reportengine#RunRow.readBatchWaits` -> `func (row *RunRow) readBatchWaits(records Reader, tip gitrepo.TagRef) ([]Finding, error)`

**Edit:**
- `internal/reportengine#RunRow`
- `internal/reportengine#timingWaitKinds`
- `internal/reportengine#runWaits`
- `internal/reportengine#ComputeTiming`
- `internal/reportengine#selectPairRuns`
- `internal/reportengine#TestComputeTiming`
- `internal/weaverengine#Active`

**Delete:**
- `internal/weaverengine#websterStateRel`

**Extends:**
- `internal/reportengine/doc.go`
- `internal/runplan/doc.go`
- `internal/websterengine/doc.go`
- `internal/weaverengine/doc.go`

**Uses:**
- `internal/weaverengine#StateRel`
- `plan:internal/runplan#ParentWait`
- `internal/reportengine#landedRunWith`
- `internal/reportengine#wantWaits`

**Intent:**
`lym report timing` counts the time a batch was recorded `waiting` as a wait, so it leaves active time.

- `runplan.ParseState` decodes a state file's bytes into the `State` both implementers embed.
  It is tolerant: an unknown key is ignored, since the implementer's own keys sit beside the run-plan ones.
  `runplan/doc.go` names it as the decoder of the run-plan part of an implementer's state file for readers outside the implementer.
- `websterengine.StateRel` returns `_lym/webster/state.json`, `path.Join(DirRel(), stateFileName)`, beside Weaver's `StateRel`.
  `weaverengine.Active` calls it where it called the private `websterStateRel`, which is deleted, so the path is named once.
  `websterengine/doc.go` and `weaverengine/doc.go` need no new sentence; they are listed for the exported path and the changed caller.
- `WaitBatch` is the wait kind of a batch waiting on its parent.
  In `timingWaitKinds` it sits after `WaitHalt` and before the landing kinds, so a stretch that is also an escalation or a halt counts once, under the earlier kind.
- `RunRow` gains `batchWaits []Interval`; an open wait has a zero `To`.
- `readBatchWaits` reads Webster's and Weaver's state files at `tip`:
  - a file the tree lacks adds nothing;
  - a failed read of the repository is an error;
  - a file `ParseState` refuses is one finding naming the file, and adds no wait.
  For each batch in batch-number order, each parent wait whose `From` parses as RFC 3339 becomes an interval, truncated to whole seconds.
  An empty `To` leaves it open.
  A `From` or `To` that does not parse is a finding naming the file and the batch, and that wait is left out.
  A state file written before card 2 holds no waits, so an older run counts none.
- `ComputeTiming` calls it for each landed row beside `readLandingWaits`, and `selectPairRuns` for each pair row beside its own `readLandingWaits` call, each appending the findings.
- `runWaits` appends each batch wait under `WaitBatch`, an open one running to `end` as an open halt does.
  `timeRun` then nets, clips and takes the waits out of active time with no change, and the markdown run and bucket tables gain the column through `timingWaitKinds`.
- `reportengine/doc.go`'s `# Timing` wait paragraph adds `batch_waiting` to its list of kinds: an implementer batch recorded waiting on the run's parent, read from the batch records of the implementer's state file.

Test, tier0: `TestComputeTiming` gains one row.
Two landed runs are built through `landedRunWith`, their state files given as `extra` files.
- One run holds a Webster batch with one closed wait 600 s long inside the span and Drift rows around it, and one open wait.
  `wantWaits` gives `batch_waiting` 600 plus the open wait's stretch to the span's close, each figure taken from the literal stamps.
  The run's active seconds drop by the same sum.
- The other run's Weaver state file does not decode.
  `wantFindings` names it, and the run's `batch_waiting` is 0.
The row adds under 0.1 s to one `tier0` run.
`TestRenderTimingMarkdown` reads its cells by header name, and `wantWaits` loops over `timingWaitKinds`, so neither needs a change for the new kind.

**ImpactSummary:** The timing report gains the `batch_waiting` kind in every run's and bucket's waits and markdown tables, lowering active time; Webster's state path gains one exported name that Weaver's `Active` now uses.

**Commit:** 5: report timing counts a batch waiting on its parent as a wait
