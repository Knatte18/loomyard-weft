```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach lens. For each guard, refusal or branch the plan adds, I checked whether its state can occur and whether the site it guards recurs on an unguarded path.

**Findings**

- LOW — Card 6, the write check `CheckResult`. The override check runs only in `setChecked` and `writeHubWide`, but the editor paths write the same files and run no check.
  - `editOne`'s worktree-layer tail (`internal/configcli/configcli.go:144-170`) calls `configengine.Edit` with no `newLoadFailure` and no module check after it.
  - `editHubWide` (`internal/configcli/hubwide.go:483`) is a separate entry from `writeHubWide` (`hubwide.go:449`), and the card does not list it.
  - So `lym config beam` (editor, worktree layer) and `lym config beam --layer default` (editor, prime) can save an override outside the allowed set, and nothing refuses it.
  - The lookup reading a refused cell as unset bounds the harm. Card 6's Intent still claims "any later write over a file holding one" is refused, and it does not name the editor path as let through.
  - Fix: list `internal/configcli#editHubWide` and `internal/configcli#editOne` on card 6 and run `module.CheckResult` after their edit, or state the editor path in the card's bound.
- LOW — Card 6, the refusal of "the config check on a file holding one" (D8). The card has no stand-alone check path: a bad override in a file is refused only by the next `--set` or `--unset` through `setChecked` or `writeHubWide`.
  - `editMachine` (`configcli.go:470-476`) runs `newLoadFailure` over `mod.CheckLoad` only, and card 6 makes `LoadConfig` pass over the key.
  - So a machine-layer edit over a stack whose Bolt file holds a disallowed override is not refused, unlike the set path.
  - The guarded site (a write over a stack holding a disallowed entry) recurs on `editMachine` and on `setMachine`'s sibling edit path. Card 6 names `setChecked`, which `setMachine` calls (`configcli.go:444`), but not `editMachine`.

**Reachable as planned**

- Card 5's `Decide` steps 1-5: each state is reachable through the card 8 readers.
- Card 11's three `acceptHeld` branches:
  - The unread level is reached by `autonomy: maybe`.
  - The unread-place step is reached because `lookupWithPlace` reads `beam.autonomy` from the task entry's own tracked file first (`internal/dobbyengine/tasksetting.go:305-310`). So the pair's `autonomy: full` reads while the unparsable Bolt file reaches only the cells lookup.
  - The override branch is reached by the Bolt file's `accept-held@full`.
- Card 12's task-strand guard: reachable from a strand that writes in a beam's worktree with no `--layer` or with `--layer worktree`.
- Card 4's `ExtraRoundOpen` on `AtHardCap`: reachable.
- Card 7's `AbsentParents` and absent-beam unread places: reachable.
- Card 1's removals leave the hook's remaining checks on reachable paths.

**Tool calls**

1. `grep` over `internal/configcli` for the `newLoadFailure`, `setChecked`, `writeHubWide` and `layerFile` sites: needed to find every config write path, which my context lacked.
2. `sed` of `configcli.go` 100-170 and 440-515 and `preset.go` 80-140: needed to see whether the editor and machine paths run any module check.
3. `grep` of `editHubWide` and of `LookupAutonomy`'s file loading: needed to check card 11's claim that the level still reads under an unparsable Bolt file.
4. `sed` of `tasksetting.go` 120-135: needed for `LookupAutonomy`'s body.
5. `sed` of `tasksetting.go` 271-360: needed for `lookupWithPlace`'s place order and which own files each place reads.
6. `grep` of `editHubWide`'s body: needed to check whether it routes through `writeHubWide` or any load check.
