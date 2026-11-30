```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F2 change set for agreement with its sibling docs, twins and cross-references.

Findings:

1. **LOW**: the once-per-pass meaning behind `InnerRunDeps.ResumeParked` no longer matches how a resume pass runs.
   - **Changed text:** `spec.Loop.ChildFlags = ["--resume-parked"]` in `internal/battencli/arm.go`.
   - **Problem:** every step process of the pass now gets `ResumeParked: true`, so the respawn count resets once per step, not once per pass.
   - **Evidence:** the siblings word it per process. `internal/battenshed/deps.go:149-152` reads "marks the dobby's resume pass … The row's first Call in the process then resets the respawn count". `innerrun.go` says "resets the count once in the process". Both are literally true, but a reader takes process to mean pass, and each row is now its own `batten step` process.
   - **Effect:** a pass that chains several Run-Shed steps resets each time. The impact looks small, since a further step follows only a `Stuck` on a real event.

Checked and consistent:
- **Loom side twin:** `loom start --resume-parked` spawns `loom drive`, which runs `loom step` with no flag. This needs no matching change, because `loomPreStepUnmarked` (`internal/loomcli/arm.go:646-715`) calls no `refuseByAct`. Only `start` and `resume` do.
- **Step loop:** the `childArgv`, `runLoop` and `runUntilStop` comments still hold with `ChildFlags` appended in `stepCmd`.
- **Comments and description:** the `resumeParked` field comment, the `battenPreStep` doc and the change description bullets agree with the code.

Noted outside my lens: the new test's doc and the description both say the resumed driver "parks again without starting an agent", but the test asserts only exit 0 and a live session. Nothing observes that the child's driver got past its first step.

Tool calls:
1. Grep of `internal/loomcli` for the act check and the loop argv. My context lacked the loom driver's side.
2. Read of `ownercheck.go` and grep of `battenshed/deps.go` and `shedrun` for the flag. My context lacked `refuseByAct` and the `ResumeParked` doc.
3. Read of `loomPreStepUnmarked` and `driveCmd`. My context lacked whether loom's drive or step refuses a parked run.
