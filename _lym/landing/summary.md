# Pin that a fresh dobby start respawns the child of a cut run

A hub stop (`lym beam stop --all`) can cut a run while it stands at Run-Shed.
The batten record stays running at Run-Shed, and the child stays running with its driver dead.
This change adds a test that pins how such a run is taken up again once the hub starts:
the dobby resumes it by itself, with no orch involved.

`TestRun_FreshStartRespawnsTheChildOfACutRun` in `internal/dobbyengine/loop_test.go`
starts a dobby fresh over that run and drives the pass it owes through the real Run-Shed row, `battenshed.NewInnerRun`.
It asserts that the start gives the run one full pass,
that the row spawns the child's driver once,
and that no notice is posted.

No production code changes.
On the current code a fresh start already owes every run the dobby drives a full pass,
and the Run-Shed row already respawns a running child with no driver at work, up to its respawn cap.

## Design decisions

- No bug is fixed.
  The trial in `docs/research/area-trial-lyt-steps-4-7.md` watched the cut run for five minutes
  and did not see whether it recovered later.
  The trial's logs also show a separate, 20-minute stall from a wait on the git host held under the remote-refs lock,
  which a separate change covers.
  No source ties that wait to the five minutes without a driver.
- The test sits with the dobby loop's tests and runs the real Run-Shed producer in process.
  The batten record the dobby sees is a hand-built `RunView` from a stubbed run listing,
  so the dobby's reading of a cut run from disk is not exercised.
  The child's spawn, its driver read and the dobby's pass spawn are stand-ins too,
  while the child's status is a seeded status file read as production reads it.
  The test covers the dobby's pass at a start and the row's respawn.

## Merge danger

**Door:** two-way
**Blast radius:** tests
