```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find everything outside the changed lines that the change forces, and report what it leaves wrong.

**Per change, the set I found:**

- **`gateslot.Choice` gains `LocalRunTime`, `LocalWait`, `FarmWait`.** Its only readers are `weighMachines`, `moveLine` and `startWait` in `internal/gatecli/farmchoice.go`, plus `TestChooseMachine`. No other package builds a `gateslot.Choice`; the grep hits were all `shuttleengine.ModelChoice`. `moveLine` and `startWait` read only fields that did not change. `TestChooseMachine` is updated in the diff. Covered.
- **New `PlacementRecord`, `ChoiceRecord`, `QueueEntry`, `Machine.String` and `Placement.Record`.** `internal/gateslot/doc.go:89` documents them, added in the diff. Covered.
- **New `RunRecord.Placement` field (JSON `placement`, omitempty).** Readers are `ReadRunRecords`, `lym gate report` and the chooser's `newRunHistory`. The field is additive, and PATTERN-tolerant-records holds. No spec or doc lists every run record field: `internal/gatecli/doc.go:628-632` names only some, and `internal/gatecli/doc.go:517` now says "each placement is traced and recorded". It is set in `writeRecord` (`run.go:811`), so every writer goes through `e.placement`:
  - tier runs in `report`;
  - retry first attempts (`run.go:643`);
  - farm no-verdict attempts (`farmroute.go:335`);
  - the build record (`build.go:88`);
  - `reportBlocked` and `reportCarried`, which get nil because the previous run's deferred reset cleared it.
  
  Covered, except the farm-rerun record (finding 2).
- **Budget record types moved from `runlog.go` to `budgetrecord.go`.** The ratchet entry in `cmd/lym/filelength_test.go:45` was lowered. The guard test checks the count mechanically. Other references to `runlog.go` are research documents that describe the run records in general and are still true. Covered.
- **The `weighMachines` and `placed` signatures changed.** The only callers are in `placeTier`, all updated. Covered.
- **New stderr line `localPickLine` for a local pick, under every host.** Tests that assert or forbid the line:
  - `farmdotnet_integration_linux_test.go:244` forbids it, on a pinned-farm refusal path that is unaffected;
  - `farmroute_integration_linux_test.go:115-127` covers the bar and no-farm rows, and its auto-barred row stays silent, consistent with `placeRun`;
  - `farmmodules_integration_linux_test.go:189` and `test_integration_test.go:2609` cover cause paths with unchanged wording.
  
  Docs: `internal/gatecli/doc.go:516-517` was rewritten. The `farmroute.go` comments on `placeRun` and `asksForFarm` match. `farmchoice.go:70` still says "waits locally exactly as with no farm", which is still true. The outcome text in `docs/research/README.md:241` and `farm-dotnet-live-trial.md:9` is still true; this change does not act on that study, so PATTERN-research-preamble is not triggered. Covered, except the doc line in finding 1.
- **The `gatecli` package doc dropped the sentence "with no farm up … exactly as with no farm".** The behaviour is unchanged and still stated at `farmchoice.go:70`. Nothing else cites the sentence. No finding.
- **Commit trailers.**
  - `Root-Cause:` on ffe8e19b0 names the missing line, log and record of `placeTier`'s local grant, which is the defect the diff removes. OK.
  - `Loosened-Check:` on 72e1b0aca names the test, the 500 ms → 3 s change and a measured cause (a 175 s tier1 run at `-p=4 -parallel=12`). The test's doc comment was updated to "a few seconds", and the timeout assertion still holds. OK.
- **Declared PATTERN changes:** none declared. **Stencils:** none changed. Nothing to check.

**Findings:**

1. **LOW · consistency** — `internal/gatecli/doc.go:516`. The doc says "A run the machine choice keeps here prints the finishes, run times and waits it compared." That is not true when the farm went down during the wait and the grant came locally. In that case the record has no `FarmHost`, and `localPickLine` prints "the farm is no longer up" with no figures. Evidence: `farmchoice.go:347-349` (the branch that prints no figures), and `chooser.go:198-200` (with `p.Farm` nil, `ChooseMachine` returns a choice with no figures).
2. **LOW · consistency** — `internal/gateslot/chooser.go:109`. The comment on `PlacementRecord.Machine` says "the machine the run took its slots on". But after a farm attempt that is rerun here, `rerunAfterFarm`'s record still carries `machine: farm`. `placeRun` calls `notePlacement` with the farm machine before `runFarm`, and nothing re-notes it for the local rerun, which takes local slots through `acquireSlot`. The rerun's record therefore names a machine it did not take its slots on. Evidence: `farmroute.go:187-189` (noted as farm before `runFarm`), `farmroute.go:337` and `410-436` (local rerun with no re-note), and `run.go:811` (`writeRecord` copies `e.placement`). Fix: re-note the placement in `rerunAfterFarm` with machine local and the rerun cause, or reword the field comment to "the machine the placement sent the run to".

Tool calls:
1. Grep for `gateslot.Choice` users, docs of the stays-local line, `runlog.go` references and the dropped sentence: users outside the manifest were unknown.
2. Grep for tests asserting the stays-local line: the test files were not in context.
3. Read the dotnet and farmroute integration rows and any stderr-equality tests: to check whether the new line breaks them.
4. Grep `PATTERN-gate-farm` and both package docs for run-record and stays-local wording: those docs were not read.
5. Grep both package docs for "run record": to find any field list the new field affects.
6. Read `internal/gatecli/doc.go:622-661`: the run record description section was not in context.

I created no throwaway repositories.
