```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I took one concrete input through each changed function and branch, including each call's failure path. Everything held.

- **`openBoard` in retrocli:** an intake strand that cannot resolve the prime now makes `lym retro` fail loudly instead of running unguarded. The env var it reads is the same one boardcli reads.
- **`newIntakeShuttle` and `Shuttle`:** every branch matches what the old `intakeShuttle` did. A shuttle-runner or reed-config failure still refuses the start, now before `Start` instead of inside it. `StrandLive`, `Deadline` and `Conclude` are unchanged in behaviour.
- **`judgeIntakeAdd` placement refusal:** priority is stored as the empty value when normal, and nothing in `boardengine` gives a note a default priority. So a legitimate import is not refused. The `ImportAsNewNote` row passes, and the `priority` row fails when the `Priority` clause is removed.
- **Red-checks I reviewed:** under each break the changed tests fail as expected: the type-label row, the placement row, the `addEntry` carry row, the F2 spec, liveness and conclusion assertions, and the F8 import.

Two things below the rubric's finding threshold:

- LOW: F1 has no regression test. `lym retro` from an intake strand can still bypass the guard if the new `openBoard` branch is removed, and no test would catch it. This is the hole the review named as critical.
- LOW: `resolveIntakeGeometry` in `internal/boardcli/intakestart.go` still builds the record path with its own `filepath.Join(beamDir, lymdirs.IntakeRecordName)`. `hubgeom.IntakeRecordPath` now builds the same path separately, so the two can drift.

Tool calls (1):
1. `grep` for `Priority` in `internal/boardengine` and for `strandNameFromEnv` in `internal/boardcli`. My context lacked any default-priority path and the strand-name env source.

No throwaway repositories created.
