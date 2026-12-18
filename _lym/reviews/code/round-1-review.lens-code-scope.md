```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the board entry's Goal points and checked whether each Goal point has a change that builds it.

**Decisions** (from the board entry's `## Goal`; the record has no `Added after Discussion` entries and no rulings):
- **G1:** Add a verb that makes a self-driven beam root-driven, run from the machine that owns the beam.
- **G2:** The verb stops the beam's dobby and orch, clears the owner and sets the root-driven mark, so the dobby and orch above drive the beam's tasks and ask its landing.
- **G3:** Runs in flight keep going and the driving dobby above picks them up; nothing restarts and nothing is lost.
- **G4:** The verb refuses, naming the way forward, on a machine that does not own the beam and on a beam that is root-driven already.
- **G5:** Update the beam docs where they say only `lym adopt` changes how a beam is driven.
- **T1:** One test takes a self-driven beam with a released task to root-driven and shows the dobby above starting that task.

**Changes → decision**
- **C1** `internal/beamcli/rootdrive.go`, plus the `rootDriveCmd()` registration in `internal/beamcli/cli.go`: the new verb. Traces to G1 and G2.
- **C2** `judgeRootDrive`, in `internal/beamcli/rootdrive.go` at diff lines 220–264:
  - The already-root-driven refusal and the owned-elsewhere refusal trace to G4.
  - The prime refusal and the no-open-beam refusal are forced by C1, since the verb needs a valid target.
  - The refusal when the worktree above is owned elsewhere traces to G3: without it, writing the mark would hand the beam's pair and runs on this machine to the other machine.
- **C3** Stop before write, in `rootDrive`: `BeamDown`, then `SetOwners`. Traces to G2 and G3, since no run is touched or restarted.
- **C4** `RootDrive` mode in `internal/boardengine/ownerset.go` and `internal/boardengine/ownerplan.go`, with its request guard and commit message. Traces to G2, as the owner and mark write.
- **C5** `internal/boardengine/doc.go`: the line about `RootDrive`. Forced by C4.
- **C6** `internal/orchcli/stop.go`: `stopOrch` now accepts `reedengine.ErrNoSession`. This is forced by C1/C3 and T1:
  - `rootDrive` calls `orchcli.BeamDown`.
  - `reedStrandOps.Strands` returns the reed status error unchanged (`internal/orchcli/cli.go:68-73`).
  - So without this change, the verb fails on a beam pair with no reed session, which is the case in the hubforge test hub and on a beam whose session is gone.
  - It also changes behaviour for the existing `lym beam stop` and `lym orch stop`, but the change sits in the one shared function that C3 must reach. I count it as forced, not unrequested.
- **C7** Docs: `README.md`, `docs/overview.md`, `internal/beamcli/doc.go` (verb list, root-driven paragraph, new `# root-drive` section) and `internal/heddleengine/glossary.md`. Trace to G5; the overview's Root-drive line is forced by C1.
- **C8** `internal/beamcli/rootdrive_integration_test.go`: traces to T1.
- **C9** `internal/boardengine/ownerplan_test.go`: new rows in `TestOwnerWritePlan` and `TestOwnerAndHoldWrites_RefuseABadRequestBeforeTheBoard`. Forced by C4.

**Decisions → changes**
- G1: C1.
- G2: C1, C3, C4.
- G3: C3 and C2's worktree-above refusal. The verb adds no run handling; it relies on the existing readers of the mark.
- G4: C2.
- G5: C7.
- T1: C8, partly; see F1.

**Findings**

1. **F1**
   - Severity: MEDIUM. Class: scope.
   - Location: `internal/beamcli/rootdrive_integration_test.go`, `TestRootDrive_HandsTheBeamsReleasedTaskToTheDobbyAbove`.
   - Summary: T1 asks the test to show the dobby above starting the task. The test only reads the prime dobby's `Tasks()` view (`Parent == prime`, `!OwnedElsewhere`) after `TickStarts()`. It never runs the dobby's start step and never asserts a start, so the start decision itself (dobbyengine's start step) goes untested by this test.
   - Evidence: the diff's `rootdrive_integration_test.go` at lines 336–370, the `t1Placement` closure and its assertions; the test's own doc comment, lines 292–294, argues the view stands in for the start.

No change traces to no decision, and every Goal point is built, T1 only partly (F1).

Tool calls:
1. `internal/orchcli/cli.go` lines 55–80, plus the log and message of commit `d80e61df`: to confirm how `Strands()` returns a no-session error, which decides whether C6 is forced. My context held only the `stopOrch` side.

I created no throwaway repositories.
