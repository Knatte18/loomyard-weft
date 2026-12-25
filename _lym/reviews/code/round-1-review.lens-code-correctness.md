```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the four changed Go functions and their new branches.

**Cases run**

`stricterVerdict` (`internal/dobbyengine/autonomyfold.go:130`)
- `("", x)` returns x, `(x, "")` returns x, `("", "")` returns `""`. Correct.
- `(operator, orch)` and `(orch, operator)` both return operator. Correct.
- `(orch, unknown)` and `(unknown, orch)` both return the unknown one, and two unknowns return the first. This matches the doc comment.

`planCellFold`, `default` case (`autonomyfold.go:96`)
- `darn-from-note@full: operator` with `note-to-task@full: orch`: result is operator, and `set` is written because the entry differs. Correct.
- The same pair with the verdicts swapped: the file's operator stays, and nothing is set. Correct.
- `note-to-task@full: ""`: the folded verdict is written. Correct.
- A name with no folded rival: `stricterVerdict("", value)` returns value, as before. Correct.
- `note-to-task@full: lym` or a null in a worktree file (`fmt.Sprint(nil)` gives `<nil>`): the unknown value wins and the folded operator is dropped. See finding 2.

`intakeStep` (`internal/dobbyengine/intake.go:49`)
- Level read, no conclusion: returns nil. Correct.
- Level fails, no conclusion: returns the wrapped level error. Correct.
- Level fails, conclusion: the line is posted at halts, `LineOwed` is set and the level error is returned. Correct.
- Level read, conclusion, `UpdateState` succeeds: `errors.Join(nil, nil)` is nil. Correct.
- `UpdateState` fails, with or without a level error: every error is returned and `errors.Is` still matches. The line stays unowed because the record is gone, as before the diff.

`ValidateMachine`, new branches (`internal/configengine/layers.go:504`)
- Empty or comment-only document: returns nil before the move check. Correct.
- Unparseable or non-mapping document: `LeafPaths` refuses it first, so the `MovedKeyIn` error branch adds no wrong result. Correct.
- Old key present, including with a null value: refused as moved. Correct.
- Old key that is now an area: refused while scalar, passed on when it holds a mapping. Correct.
- Key both moved and retired as a machine key: refused as moved, in the same order as `ValidateLocal`. No spec I read holds such a key.
- Two old keys: only the first in sorted order is named. See finding 1.

`machineMoveWayForward` (`layers.go:11` of the hunk, `layers.go:476`)
- New path is a machine key: prints a machine-layer `--set`. After the unset, `Set` accepts it. Correct.
- New path is a guard key: prints a default-layer `--set`. Correct.
- New path covered by no category: falls to the default layer. Correct.
- Real case, `gate.gates.webster` to `gate.gates.weave`: `RemoveKeys` drops the emptied `gates` mapping, and the default-layer set takes a flow mapping for a per-name entry. Correct.
- Machine file holding another refused key as well: the printed unset is refused. See finding 1.

`arbiterRecipeDescription`, raddle case (`internal/loomcli/arbiterprompt.go:44`)
- A raddle recipe gives "…lands no code. Its repair verbs…". Correct.

**Findings**

1. **LOW, design.** `internal/configengine/layers.go:476-483`, `machineMoveWayForward`.
   - Summary: the printed `--unset` is refused when the machine file holds a second refused key, such as another old key or a guard key.
   - Trace: `setChecked` compares the load error before and after the write. The error before names the first key and the error after names the second. `newLoadFailure` treats a different error as new, so the write is rolled back.
   - A single command that unsets every bad key works, but the refusal names only one.
   - Reach today is narrow: `gate` is the only spec I read with both a machine key and `MovedKeys`, and it has one moved key. It therefore needs another refused key in the same file.
   - The rollback rule is older than the diff and affects other refusals too. The diff is what now prints a concrete command that meets it.
   - Evidence: `internal/configcli/configcli.go:367-384` (`setChecked`) and `:411-416` (`newLoadFailure`); `internal/gateslot/config.go:336`.

2. **LOW, design.** `internal/dobbyengine/autonomyfold.go:86-87` and `:96`.
   - Summary: with an unknown `note-to-task` verdict, the fold drops a folded `operator` while its report line says that verdict "moves to note-to-task@full".
   - Trace: `darn-from-note@full: operator` with `note-to-task@full: lym` puts the old row in `unset`, adds the "moves to" line, then keeps `lym`. Nothing is set, so the operator verdict is gone and the report is false.
   - The result is not new: the old code lost it too, in both name orders. The diff now states the behaviour in the helper's comment.
   - A later write over such a file runs `CheckAutonomyCells`, which checks every entry that is not a retired one, so the bad value may still surface there. I did not trace whether `lym` counts as retired.
   - Evidence: `autonomyfold.go:78-96`, `:130-141`; `internal/dobbyengine/autonomycells.go:276-311`.

No finding for `intakeStep` or `arbiterRecipeDescription`.

**Tool calls**
- The rest of the saved pattern output, with the `gates` template and its key names: my context held only a preview of the refusal pattern and lacked the template's entry shapes.
- `yamlengine.SetSparse`: needed to run the printed default-layer `--set` on a per-name entry; the manifest covers only `LeafPaths` and `RemoveKeys`.
- `CheckAutonomyCells` and the refused-override declarations: needed to see what happens to an unknown verdict after the fold; not in the manifest.

I created no throwaway repository.
