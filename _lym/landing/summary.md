# Give the dobby its own memory scope and restart the prime's when it dies

A dobby started from the orch's pane counted against that pane's memory cap, together with every batten pass it spawned.
The kernel's OOM killer could then end the dobby, and nothing started it again,
so landed runs were not cleared and released tasks did not start.

- **Own scope.** Once a dobby holds its lock, it moves into `lym-dobby-<pid>.scope`,
  whether `lym beam start` ran in a pane or in a host shell.
  The new key `beam.dobby_memory_max_mib` (default 16384) caps the scope's memory, and a cap above 0 also forbids swap;
  0 sets neither limit.
- **Restart.** The prime's orch watcher reads the dobby's lock once a minute.
  After two reads in a row find it gone, it brings the prime up again and tells the orch of the start or of its failure.
- **Cause of death.** A fresh dobby writes a line to its log when the kernel journal shows
  that the OOM killer ended the previous one.

## Design decisions

- **The cap is per dobby.** Each dobby, a beam's included, gets its own scope and reads its own worktree's value at start.
  The key takes a machine override, not a local one.
- **A failed move does not stop the dobby.** It runs on where it was started and logs why at Warn and in `dobby.log`.
  A Windows host, or one whose environment names no user bus, logs at Info only.
  A `beam.yaml` that does not load gives a scope with no cap.
- **A running dobby moves too.** A dobby that re-execs onto this binary enters a scope and records its cgroup.
- **One start per absence.** A dobby that is gone again before it has read live is not started a second time;
  the orch is told once more and pointed at the dobby's log.
  A start that finds the dobby already live tells the orch nothing.
- **Only the prime is watched.** A beam's dobby is not restarted.
- **The check's state is in memory.** A watcher re-exec or restart may start the dobby, and mail the orch, once more.
- **Re-exec waits for the check.** The watcher re-execs onto a new binary only when no step of the check is running,
  so an exec cannot cut a start halfway.
- **Test binaries never move.** A dobby run by a test stays in the cgroup it was started in.

## To check by hand

- The watcher's binary re-exec must not cut a dobby start in flight (the `WatchBinary` closure in
  `internal/orchcli/watch.go`).
  The lock it takes is tested on the check's side only; the `TryLock` closure itself has no test.
- Start a dobby from the orch's pane on a systemd host and confirm that it and its batten passes are in
  `lym-dobby-<pid>.scope` with the configured `memory.max`.
- End the prime's dobby with the orch watcher running and confirm that it comes back after two reads
  and that the orch gets one line.
- Confirm that a real OOM kill of a dobby shows up in the next dobby's log.

## Merge danger

**Door:** two-way
**Blast radius:** hub
