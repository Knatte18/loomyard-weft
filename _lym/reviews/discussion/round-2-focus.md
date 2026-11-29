---
round: 2
exclude_lenses: []
focus:
  - "Bootstrap and first server binary (decision-record.md D1, D2, D5, D7): what the snippet sends, accepts and executes as root, what a LAN observer or a host answering a candidate name gains, how the binary is linked, and what happens on a cut download, a binary that cannot start on Septim, or a changed handshake. Does each stated Bound match the mechanism?"
  - "Farm server lifecycle (D2, D7, D9, D10): a second start from the same or another hub's shortcut, the start-time sweep against live runs, how a new pairing reaches a running server, what `--probe` checks, what remains after a swap that fails, and what grants do while an update waits with two callers of different builds."
  - "Isolation and leak bounds on Septim (the Goal, D3, D9, D11, D13, D19): swap, mounted Windows drives, WSL interop, the way the run's network namespace and user are created and whether that is pinned for Septim, token and directory modes, and what runs of different pairings share."
  - "Reuse of the existing gate code (D11, D12): check against `internal/gatecli` (`tierrun.go`, `run.go`, `child.go`, `strayfiles.go`) that the runner's env, `TMPDIR` (PATTERN-lym-files), rendering and counting split, tree layout, prebuilt binary identity, logging and process cleanup hold as the record states them."
  - "Local and farm slot handling (D14, D15, D16, D17): which lease and which untracked-file listing a local rerun holds, which data the chooser reads for the local queue against `internal/gateslot`, how per-host durations come from `longWait` in `detachfront.go`, a tier asking more slots than the farm offers, and where the shared build step runs."
  - "Premises and testability (D8, D10, D13, Constraints, Auto-mode assumptions, Acceptance criteria): RAM root size and trim trigger, package install on a fresh distro, a module the caller cannot send, and whether every tier1 criterion can run as a non-root user on Neve."
---

No lens is excluded: each of the lenses the round ran returned at least one finding at MEDIUM or worse.
