```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions** (the decision record holds only the board entry under `## Goal`, with no `Added after Discussion` entries):

- **G1:** `stopOrch` marks the orch run stopped and interrupted through shuttle.
- **G2:** the `runOutcomeStopped` keep in `sweepOrphans` then spares the directory, so it lasts until the resume.

**Changes → decision**

1. **`Runner.RecordInterruptedStop` and the `stopRecorded`/`recordStop` split** (`internal/shuttleengine/stop.go`) → G1, the "through shuttle" entry point.
2. **The `orchCLI.recordStop` field, its `wireCLI` wiring and the record call in `stopOrch`** (`internal/orchcli/cli.go`, `internal/orchcli/stop.go`) → G1. Together with change 1 it builds G2: the record reads `stopped` and interrupted, so the existing keep spares the directory. `sweepOrphans` itself needs no change.
3. **`setAside(spec.ResumeRunDir)` in `Runner.start`** (`internal/shuttleengine/run.go:686-688`), its `doc.go` line and its `run_test.go` assertion → forced by changes 1 and 2.
   - The orch's resume is an `Unawaited` `StartSession`, so `takesPlace` is false.
   - It also sets `ResumeSessionID`, so `resumeInterrupted` never runs (`crashresume.go`).
   - Without this line, nothing ever sets aside an interrupted stopped orch run once its session is resumed, and every stop-and-resume cycle leaves one directory the sweep keeps for good.
   - The entry's "until the resume" bounds the keep at the resume, and this line is what ends it there.
   - It reaches every `Runner.Start` that names `ResumeRunDir`, including the PR-Review and sampler sessions (`landingshed/prsession.go:324-326`, `loomshed/samplersession.go:397-399`). Both re-record the new `RunDir` after the start, so neither reads the set-aside directory again.
   - Narrowing it to the orch would need a role-specific branch in shuttle. I judge it forced and raise no finding.
4. **Docs**: `internal/orchcli/doc.go`, the `stopCmd` Long text and the `internal/shuttleengine/doc.go` lines → forced by changes 1–3.
5. **Tests**: `TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep`, the `TestStop` rows, and the `TestRunner_Start_SweepKeepsTheResumedRunDir` assertion → forced by changes 1–3.
6. **`completionsignal_enforcement_test.go`**: the audited key `stopRecorded [Errorf]` becomes `recordStop [Errorf]` with the same count, 1 → forced by the split in change 1, since the `Errorf` return moved into `recordStop`.
7. **`accountkit.SeedHome` in orchcli's `TestMain`** (`internal/orchcli/testmain_integration_test.go:165-171`, commit f4fadf3) → no decision, and no traced change forces it.
   - `TestStop` fakes `recordStop`, and none of the diff's code reads an account in these tests.
   - It makes the package's tests independent of the accounts the host machine registers, the same seeding `gatefixer` and `battencli` already do.

**Decision → changes**

- **G1:** changes 1 and 2.
- **G2:** changes 1 and 2 through the existing keep, with change 3 ending the keep at the resume.

**Findings**

- **LOW, `scope`** — `internal/orchcli/testmain_integration_test.go:159-171`. The `TestMain` account seeding (commit f4fadf3) traces to no goal point, and the diff's changes don't force it. `_lym/landing/summary.md` doesn't mention it either, so the change description's account of the diff is incomplete.
  - Evidence: `git show --stat f4fadf3` touches only this file, with a subject-only message. `cli_test.go:639-646` fakes `recordStop`.
  - Fix: keep the seeding, since it makes the tests hermetic. Add a line to the change description's `## Tests` section saying the orch CLI tests now seed a test home with account 1, so a launch on auto doesn't depend on the host's registered accounts.

Tool calls:
1. `git show --stat f4fadf3`, a grep for `accountkit.SeedHome` users, and the `SeedHome` doc comment. My context lacked what that commit touches and whether other packages already seed a home this way.

No throwaway repositories created.
