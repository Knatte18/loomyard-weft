---
round: 1
focus:
  - "internal/orchcli/moveaccount.go `checkOrchAccount` and internal/orchcli/start.go `startOrch`: when the bring-up runs in the orch's pane, does a failed account check always end with a running orch? Trace the live-strand path whose watcher is alive and the one whose watcher is dead, and the watcher's own behaviour while the detached move is pending, including a watcher that exits because the strand is removed mid-relaunch."
  - "internal/orchcli/moveaccount.go `moveAccount` with `always=false`: the detached `--on-failed-check` run waits on `awaitExit`, then reads the orch state afresh. Settle that it skips a relaunch when the orch changed or died meanwhile, that it spawns the watcher as the commit message claims, and that the 30-second wait cap cannot start the relaunch while the bring-up still runs."
  - "internal/orchcli/cli.go `callerInPane` wired to `proc.IsAncestor` and the `strand.PanePID` argument: is the ancestry test correct on every platform lym supports, and for a dead or unlisted strand with a stale or zero pane pid? Does a caller outside the pane, or a nil seam, keep the old inline `renewOrchAccount` behaviour?"
  - "Scope against the decision record's Goal: the operator accepts the relaunch on the account `beam.account` names and ending the old orch; the fault is that no new orch starts, whoever called and from where. Does the diff cover every caller that can run the relaunch from inside the orch's pane, or only `lym beam start`/BeamUp? Look for other paths reaching `renewOrchAccount` or removing the orch strand."
  - "Tests in internal/orchcli/accountrenew_test.go: does a test pin the in-pane hand-off path (detached check started, no inline renewal) and the outside-pane path, with literal expected values rather than values computed by the code under test? Check that no existing assertion was widened or removed, and judge test economy."
  - "Documentation and comments: the `lym beam start` help in internal/beamcli/cli.go, `doc.go`, the `move-account` Long text and the new doc comments against the diff's behaviour, and the repository's own docs-with-the-change rule in CLAUDE.md and the module docs it names. Check for names of the tooling in repository text and for the `Root-Cause:` trailer naming the defect the diff removes."
---

Seed focus for round 1.
The answer key is a decision record alone, and its sections below `## Goal` are empty, so the board entry is the measuring stick.
