```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each changed function and branch in the diff on concrete inputs.

**List, per function or branch: the case I ran and the verdict**

- `ValidateLocal` confinement branch (`layers.go:406-416`):
  - Case: doc `name: x`, with `name` classified Confinement.
  - `name` is `KeyName` ("mod.name"), and the way forward is added to the refusal. The result is marked `ErrInvalid` through `errors.New` with no `%w` chain lost.
  - Doc `run: x` with `run` Executable keeps the old message with no way forward.
  - Correct.
- `defaultLayerWayForward`:
  - Case: module `shuttle`, path `tenting`.
  - It gives `set it in the hub's default layer with "lym config shuttle --layer default --set tenting=&lt;value&gt;" from the hub's prime worktree; a session lym refuses the verb from reports status: FAILED and the orch runs it` (`config.go:29`).
  - Correct.
- `closedToWorktree`: Executable, SourcedFile and Confinement give true; None, Guard, CrossPair and Machine give false. Correct.
- `ValidateWorktree`:
  - Empty or comment-only doc: `LeafPaths` gives `[]`, so it returns nil.
  - Unparseable doc: `MarkInvalid(err)`.
  - `gone_run: x` with a retired Executable key: skipped.
  - `run: evil`: refused with the full name, the unset and the default set.
  - Open-map unit `buttons.task`: covered by `buttons`, so refused; the unset is `--unset buttons.task`, which `RemoveKeys` handles by dotted path.
  - `labels.a` with labels CategoryNone: passes.
  - Correct.
- `readLayers` worktree case:
  - Hub (`Board` set, per-worktree module): `ValidateWorktree` runs before the selector check, and its error is wrapped with the file path and still marked `ErrInvalid`.
  - Standalone (`Board` empty): skipped.
  - Hub-wide module in a hub: `LayerFile` gives no worktree layer.
  - `anchorLayers` false: skipped.
  - Correct.
- `validateOverride(base)`, `setEntries`, `setSparse`:
  - Hub default as sparse base: `base=true`, nil, the same as before, since the default layer had no case.
  - Standalone worktree base: through `setEntries`, `base=true`, nil; the full-base path never calls it.
  - Hub worktree: `base=false`, `ValidateWorktree`.
  - Local and machine: unchanged rules.
  - A refused write writes nothing in every case: the check runs before `MkdirAll` and `AtomicWriteBytes`.
  - Correct.
- `Edit` with the early return removed:
  - The base layer still returns early, so the only layers that reach `validateOverride(…, false, …)` are hub worktree, machine and local; the default layer is never above the base.
  - Hub worktree, file absent, editor leaves it empty: `EditPath` aborts and removes it, the same as before.
  - Hub worktree save adding `key2: evil`: refused, previous bytes restored.
  - Created file refused: removed (`readErr != nil`).
  - A non-selector worktree save now also gets the restore path.
  - Correct.
- `configcli` way-forward run:
  - With a closed key in the worktree file, `--layer worktree --unset run`: `Unset` runs no category check. In `setChecked`, `before` fails with `ErrInvalid` and `after` is nil, so `newLoadFailure` is nil and the write goes through.
  - Default-layer set from the prime: `checkHubModule` loads `Dirs{Board}` alone, so the worktree file does not get in the way.
  - Correct.
- `ValidateMachine` with `tenting`: shuttle has no machine layer (`HasMachineLayer` is false), and even if it did, Confinement is not Machine, so the key is refused. Correct.
- `TestLoadConfig_TentingOnlyFromTheHubDefault`:
  - Default-on row: the anchor's `# none` passes, and `Tenting` is true.
  - Worktree row: the `ValidateWorktree` error holds `"shuttle.tenting"` and the default set.
  - Local row: the `ValidateLocal` confinement message holds both.
  - All rows assert `errors.Is(ErrInvalid)`.
  - Correct.
- `TestRunner_TentingChanged` with `Dirs{Board}` only: the default file is the base, `FindBaseDir(board)` finds the `_lym` that `MkdirAll` created, and `tentingNow` re-reads the same source. The rows still flip the switch the runner compares. Correct.

**Findings**

None. I found no wrong result, swallowed error or inconsistent failure state in the changed code.

Outside my lens, in one sentence: `internal/configreg/configreg_test.go:255` `wantLocalDenied["shuttle"]` is still `{"deny_python", "run_dir"}`, while shuttle's `LocalDenied` now includes `tenting`, so `TestModules_EveryTemplateKeyClassified` looks like it will fail; that belongs to the gate and affected-set lenses.

Tool calls:
1. grep of `boardDirWayForwardClause` and of `ValidateLocal`'s `name` variable: the text of the way-forward clause and where the key name comes from were not in my context.

I created no throwaway repositories.
