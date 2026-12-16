# Pin that a fresh dobby start respawns the child of a cut run

A hub stop (`lym beam stop --all`) can cut a run while it stands at Run-Shed.
The batten record stays running at Run-Shed, the child stays running with its driver dead,
and the only spawn confirmation is the one the ended pass wrote under its own pid.
This change adds a test that pins how such a run is taken up again once the hub starts:
the dobby resumes it by itself, with no orch involved.

`TestRun_FreshStartRespawnsTheChildOfACutRun` in `internal/dobbyengine/loop_test.go`
starts a dobby fresh over that run and drives the pass it owes through the real Run-Shed row, `battenshed.NewInnerRun`.
It asserts that the start gives the run one full pass,
that the row spawns the child's driver again because no later process holds the cut pass's confirmation,
and that no notice is posted.

No production code changes.
On the current code a fresh start already owes every running run a full pass,
and the Run-Shed row already respawns a running child with no driver at work, up to its respawn cap.

## Design decisions

- No bug is fixed, and the test passes before and after this change.
  The run that stood without a driver after a hub restart was held by the machine's wait on the git host,
  slept under the remote-refs lock while the network was down.
  A separate change covers that wait.
- The test sits with the dobby loop's tests and runs the real Run-Shed producer in process.
  Only the child's spawn, status and driver reads are seams,
  so the test covers both halves of the resume, the dobby's pass at a start and the row's respawn.

## Merge danger

**Door:** two-way
**Blast radius:** tests
