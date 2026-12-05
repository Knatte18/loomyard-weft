```yaml
lens: code-correctness
outcome: reported
```

My task: the code-correctness lens, running each function and branch the diff adds or changes with a concrete input.

**Functions and branches traced**

- `runprofile.ReinterpretArrasDropped` and `dropOwnArrasKey` (`internal/runprofile/reinterpret.go:165-221`): all correct.
  - **Empty file:** document kind is 0, so the file comes back unchanged.
  - **Root is a list:** `Decode` fails and the parse error is returned.
  - **A scalar profile:** the type assertion gives a nil map, so nothing is held and it is skipped.
  - **`defaults.arras: solid` plus a `solid.arras` block holding `loom.split`:** both keys are removed, comments and key order are kept, and each drop gets its own flagged line.
  - **`light: *b` aliasing an anchored `base`:** the alias node is not a mapping and `base` holds an anchor, so both are flagged and the file is left as it is.
  - **The arras key supplied only through `&lt;&lt;`:** `holdsBesideOwnKey` is true, so it is flagged.
  - **An alias inside an arras block pointing at an anchor in another profile:** `holdsAnchor` does not follow aliases, so the block is dropped and the anchor elsewhere stays valid.
  - **An anchor defined inside the arras block:** the whole entry is flagged, so no dangling alias is left.
  - **A mix of dropped and flagged entries:** it returns the rewritten bytes with every flagged line.
- `loomcli.raddleFilingRefusal` (`decision.go:1361`): all correct.
  - **A `raddleFileRow` error:** it returns `""` and the error, and the caller refuses with "read the run's raddle filing".
  - **No row:** it returns `""` with no error.
  - **Not done, still a task, board not holding the parts:** it returns `""`.
  - **Done with parts a and b:** the new single refusal text names "part-a, part-b".
  - **Not done, entry not a task, no parts:** `names` becomes "its parts" and the resume-first clause is added.
- `decisionVerb`, `decisionStoreVerb`, `decisionReplaceVerb`: `currentRow` is still declared and still used by the other checks, so the new signature is correct.
- `raddleProposeVerb`: with `NoticeSession` 0 and `Session` 1, `needsNotice` is true and the notice is posted. A legacy state recording `perch` now posts a notice and is told to put the proposal to the operator. That is harmless, since no recipe starts a run in perch mode. Correct.
- `raddleApproveVerb`: a legacy perch state is no longer refused and the normal checks apply. Correct.
- `raddleWrite.firstMode`:
  - `AutoApprove` returning true gives auto mode, and false gives interactive. Correct.
  - When `AutoApprove` fails, `p.fail` names the key. Correct.
- `raddleFile.Call` and `finish` (`internal/loomshed/raddlefile.go`):
  - **Tasks shape in auto mode under the Raddle-Write status:** claim, commit, file, notify, then `EndEntry`. Correct.
  - **An entry already a project with neither the store test nor the board test holding:** `haltOverProject`. Correct.
  - **`EndEntry` failure:** halts naming the step. Correct.
- `boardengine.FileRaddle`:
  - **A repoint refused because of a run lock:** the record files written for the parts are removed, and there is no longer a former-record restore to skip. Correct.
  - **`ProjectEntry` slug equal to `RunEntry`:** this would now go through `fileRaddleEntry`, but the checks run earlier block it (`slug-sketch`). Correct.
- `judgeRecordReplaceIn` and `UpsertTaskWithRecord`:
  - **Discussed entry, no pair, weft not live:** passes, and the weft probe is called. Correct.
  - **`pairExists` true:** refused before the probe. Correct.
  - The old error path from reading the raddle store is gone, so no error is swallowed. Correct.
- `checkRunLocks`: a held entry whose scope changed is refused, and the Sketch end still passes. No other entry shape is let through. Correct.
- `startGuard.refuseProject`: a grouping project found at Run-Shed is refused naming `lym beam create`. Correct.
- `clearDoneRun` and `restoreDoneRunRecords` (`internal/battencli/cleanup.go:213-295`):
  - **The records commit fails:** status and child recipe are written back. Correct.
  - **A legacy filing-mark file on disk:** `removeRunRecords` removes and stages the whole `RunDirRel` (`cleanup.go:491-499`), so no stale tracked file is left. Correct.
- `battenRunCommitPaths`: a run dir with status and child recipe stages exactly those. Correct.
- `battenCommitStatusDeps.SetBoardStatus` and `loomCLI.commitStatusDeps`: now an unconditional write; an absent or done entry is left untouched by the board seam. Correct.
- `raddleBoardContext`: the unreadable-state error path is gone, so nothing is masked. Correct.
- `raddleparser` checker `slugs` (`check.go`): a project slug equal to the Sketch now always reports `slug-sketch`. Correct.
- `loomengine` `Config.Caps`, `LoadConfig`, `ResolveReview`, `ResolveJudge` and `loomSegmentSettings`:
  - **Hub `loom.yaml` still holding a `split:` area:** `LoadConfig` decodes with plain `yaml.Unmarshal` (`config.go:830`, not strict), so the leftover area is ignored and the base layer only gets the warning. Correct.
  - **An unknown perch in `Caps`:** falls back to the shared values. Correct.
- `raddleModeRules`: a legacy `"perch"` mode takes the default branch, the auto text. Correct.
- `shedrun.ValidateRecipe`, `shedcli.lookup` and `childRecipeSupported`: `"arras"` is refused, and the message lists every recipe name. Correct.

**Findings**

None. Every branch I traced gave the correct result and reported its errors. The config-layer question, a local layer holding `loom.split.*` keys, is outside this lens, and the handler already holds it.

**Tool calls**

1. `internal/battencli/cleanup.go` 200–262 and a grep for the records removal: to see which paths `clearDoneRun` stages, so I could tell whether a legacy filing mark stays tracked.
2. `internal/loomengine/config.go` decode calls and `configengine/config.go` 275–322: to see whether loading `loom.yaml` refuses a leftover `split` area.

No throwaway repositories were created.
