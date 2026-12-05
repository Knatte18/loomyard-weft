---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed tmux-tier test needs a live orch strand, which the repository's only hosts for one, smoke_cycle_test.go and smoke_live_test.go, start from a real Claude Code session and skip without one. Added a tier0 test of the F1 guard instead, which is the break the proposed test would catch."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- F1 (`61f35ee64`): `moveAccountCmd` in `internal/orchcli/moveaccount.go` reads `proc.IsAlive(afterPID)` again after `awaitExit`.
  A starter still alive leaves the orch unmoved and writes an error through `output.Err` that names the way forward.
  The `move-account` help and `_lym/landing/summary.md` now say the move relaunches only once its starter has exited.
  `moveAccountWaitCap` is unchanged, since how long a typical `--all` run takes on this machine is unverified.
- F2 (`debc87825`): `IsAncestor` in `internal/proc/proc_windows.go` walks the parent pids of a `CreateToolhelp32Snapshot` snapshot, and `internal/proc/doc.go` matches.
  `GOOS=windows go vet ./internal/proc` is clean; the x/sys v0.45.0 names exist as the review assumed.
  The function does not run here, so it is untested on Windows.
- F3 (`61f35ee64`), fixed differently: added `TestMoveAccountVerb_LeavesTheOrchAloneWhileTheStartingProcessStillRuns` in `internal/orchcli/accountrenew_test.go`, a tier0 test.
  It runs the verb with `--after-pid` set to the test's own pid and checks a failure naming the starter, with no renewal, start, removal or watcher.
  The tmux-tier test the review proposed is not written, for the reason in the frontmatter.
  Red-checked: with the guard disabled by `if false && ...`, the test failed through `lym gate test --tier 0`; the restore left `git diff` empty of the break.
- F4 (`15a3a10a1`): added the review's sentence to `docs/reference/claude-accounts.md`.
- F5 (`61f35ee64`): `StartAccountMove`'s doc comment names the watch log and the `go test` no-op again.
- Self-check follow-ups (`03319c291`): the in-pane warning, the `checkOrchAccount` doc, `internal/orchcli/doc.go`, the `beam start` help, `internal/claudecli/doc.go` and the operator reference now state that a starter still running after the wait leaves the orch unmoved.
  `awaitExit` and the guard use `proc.IsRunning`, so an exited but unreaped starter no longer aborts the move.
  Windows `IsAncestor` requires the pid in the snapshot before it matches.

## Self-check

- fix-code-correctness, LOW, warning and help promise an unconditional relaunch: fixed as proposed.
- fix-code-correctness, LOW, Windows `IsAncestor` matched a dead parent pid: fixed.
- fix-code-correctness, LOW, zombie starter counted alive: fixed by `proc.IsRunning`.
- fix-consistency, LOW, `beamcli` help and `orchcli` doc stale: fixed.
- fix-proposal, MEDIUM, warning and operator reference omit the dropped relaunch: fixed.
- fix-proposal, LOW, zombie starter: duplicate of the correctness finding, fixed.
- fix-affected-set, LOW, `orchcli/doc.go` stale: duplicate of the consistency finding, fixed.
- fix-affected-set, LOW, `claudecli/doc.go` says the relaunch outlives the caller: fixed.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
