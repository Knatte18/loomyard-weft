```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F2, F3 and F7 fixes.

- **F2** (`runner.go`): `slices.Clone(sessionBusEnv)` plus `"GOTMPDIR"` leaves `sessionBusEnv` unmodified. `FinalEnv.Apply` drops a sent or tier-env `GOTMPDIR`, and `attempt.go:95` and `attempt.go:133` apply it to both the prebuild and the commands. No `Set` entry I saw re-adds it. The added `GOTMPDIR=/elsewhere` entry was red-checked: `TestRunnerMode` failed with the fix removed.
- **F7** (`child.go`):
  - A failed `StartTime` makes `KillTree` return `false, nil`, which logs the new warning and then runs `cmd.Process.Kill()`.
  - A `/proc` read error or a kill error logs the existing failure warning.
  - A successful group kill logs neither.
  - On Windows every cancel that reaches this branch now logs the warning, which is accurate because only the child is killed there.
  - The return value is unchanged, so no caller is affected.
- **F3**: only comments changed.

Findings:

- **LOW**, `internal/farmserve/doc.go`, the added line "It removes GOTMPDIR too, so a sent one cannot point a run's temp files outside the run.": "It" has the wrong antecedent. The sentence before it is "A command that sees one starts in a scope of that bus, which the farm has none of.", so "It" reads as that command, or the farm, and not the override set. Naming the subject ("The override set removes GOTMPDIR too, …") fixes it.

Tool calls:
- One grep for `Final.` and `GOTMPDIR` in `internal/gaterun`, `internal/farmserve`, `internal/gateslot` and `internal/lymtemp`: my context did not show where `RunAttempt` applies the override set.
