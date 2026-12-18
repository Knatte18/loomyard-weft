---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Two parts of the proposed change are wrong. `selfexec.New().Check()` inside the closure builds a new watcher on every call, which records the current binary as its start identity, so the re-exec would never fire. A blocking lock around the start alone stalls the orch cycle for the whole bring-up, and lets the waiting re-exec run between the start and the post that reports it. Instead one selfexec instance is kept, its check is skipped with TryLock while a step runs, and the lock is held over the read, the start and the posts through a new DobbyWatch.Hold."
  - id: F2
    disposition: fixed-differently
    reason: "A second Live read right before Start runs back to back with the second read, while a dobby can take its lock during the bring-up that Start runs. Instead Start reports whether the bring-up found the dobby live (BeamUpReport.Dobby is OutcomeLive), and the check then ends the absence and owes no line."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed wording, a host with no user bus, still claims Info for a host that has no user bus but whose environment names one. busctlPath returns ErrNoUserBus only when the environment names none (internal/proc/processscope_linux.go:72), so both sites say that."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Restoring both line splits takes internal/dobbyengine/doc.go to 1002 lines, past the 1000-line cap (cmd/lym/filelength_test.go:118). The words `the orch` are back, in a bullet that fits one line, and the chase paragraph stays joined."
---

## Changes

- **F1:** `DobbyWatch.Hold` is locked over each step of `WatchDobby`.
  The `watch` verb re-execs only when it can take that lock.
  The `WatchDobby` doc, `orchengine/doc.go` and `orchcli/doc.go` say the check's state is in memory.
- **F2:** `DobbyWatch.Start` returns `foundLive`.
  `beamUpWorktree` returns the bring-up report, and lives in `internal/orchcli/dobbywatch.go` because `start.go` is held by a file-length ratchet.
  The ratchet entry for `start.go` is lowered to its new length.
- **F3:** both files are in `unboundedWaitFiles`.
- **F4, F6:** the `confine` doc and the change description are corrected, and the blast radius is `hub`.
  The change description also records the F1 and F2 behaviour.
  `lym loom validate-description` passes.
- **F5:** the re-seed writes `Cgroup`.
- **F7:** as in its disposition.

Red checks, tier 0, each seen failing with its code broken and passing after the restore:

- `TestWatchDobby`, without the `Hold` lock: `Start ran without Hold locked` and `Post ran without Hold locked`.
- `TestWatchDobby/AStartThatFindsTheDobbyLiveTellsNothingAndEndsTheAbsence`, with the `foundLive` branch disabled: `starts = 1; want 2`.
- `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor`, with a 500 ms literal added to `internal/orchcli/dobbywatch.go`: `sub-second duration`.

The `TryLock` wrapper in the `watch` verb has no test and was not red-checked.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, docs still said the check starts the dobby through `BeamUpWorktree`: fixed.
- fix-code-consistency, LOW, the header of `dobbywatch.go` did not cover `beamUpWorktree`: fixed in the header, since moving the function back to `start.go` passes its ratchet entry.
- fix-proposal, MEDIUM, F4's wording still misstated which hosts log at Info: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
