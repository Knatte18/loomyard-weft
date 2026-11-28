```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its surroundings.

1. **LOW**: `internal/shedrecipe/registry.go`, new exported `LoomRecordWriteEngine`.
   The package doc's list of loom row-engine constants was not updated.
   Evidence: `internal/shedrecipe/doc.go:19` reads "LoomRecordEngines, LoomSeedEngine, LoomBuildEngines and LoomFinalizeEngine name the engines of a loom recipe's rows."

2. **LOW**: `internal/loomcli/jacquardrecord_integration_test.go`, new subtest `UnreadableBoardRefusesNamingTheWayForward`.
   The doc comment of `TestLoomStart_JudgesAStoredRecordOnAFirstStartOnly` was left as it was.
   It describes only the missing-record refusal and the passing cases, not the refusal when the board does not read.
   Evidence: "A jacquard entry with none is refused before any status file is written ... An entry with a stored record, an undiscussed tapestry entry and a start over an existing status file pass the check, so each goes on to refuse at reed Up instead."
   The `## Tests` bullet for this test in `_lym/landing/summary.md` omits the case too.

3. **LOW**: `internal/loomcli/sharedbootstrap.go`, `noStoredRecordStartRefusal` now writes `rm '%s'`, while its twin `disagreeingSeedRefusal` in the same file still writes `rm %s` unquoted.
   The two refusals now render the same step on the same seed path differently, and the twin still breaks on a path with a space.
   The review's F9 prose names this ("`disagreeingSeedRefusal` has the same gap, and the diff copied it"), but its `fix` key changes only one of the two.
   Quoting the twin would also touch whatever test pins its text; `internal/loomcli/smoke_prebootstrap_integration_test.go:334` holds an unquoted `"rm " + shedrun.SeedFile(...)` that I did not confirm belongs to it.

Tool calls:
- grep of `internal/loomcli/step.go` and the `KindUnseeded` declaration: my context held neither, and I needed to check whether the step side's kind docs or help still agree. This yielded no finding from the fix.
