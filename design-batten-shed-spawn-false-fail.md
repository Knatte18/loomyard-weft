# Batten Run-Shed fails while its inner run lives on

`batten-shed-spawn-false-fail` · Task · bug, batten, loom · running · Code-Burler-Review

## Seen (2026-12-03)

`production-file-size-cap`: batten's Run-Shed failed at 11:15 UTC with
"spawn inner shed run: loom: driver did not take its driver lock; see .lym/loom/driver.log".
The `driver.log` was empty, and the inner run went on: it was running Darn-Write minutes later
and reached Finalize at 11:27, while batten still showed `failed` at Run-Shed and the dobby kept posting run-watch notices.
`lym loom resume` in the worktree answered "the run is already running".
The step envelope records `binary_changed: true`, so the driver may have started slower than the spawn's wait for its lock.

## Idea

The spawn's lock check treats a driver that takes its lock late as failed.
Either it waits longer, or Run-Shed, on resume or on its next step,
adopts a live inner run that holds its driver lock instead of staying failed.
