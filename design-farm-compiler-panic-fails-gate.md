# Farm gate reports a Go compiler panic on a peer as a failure of the change

`farm-compiler-panic-fails-gate` · Note · bug, farm, gate

Imported from [issue #538](https://github.com/Knatte18/loomyard/issues/538).

**What happened.** A verify gate run on a farm peer failed with its only failure a Go compiler panic in `go vet`, reported at `internal/tenting/sockets.go:49:6`, a file the change under test did not touch. The same gate passed with `--host local`. A gate fixer was started on the failure. The agent's note:

> The same gate passes with `--host local`, so there was no source to fix, and a rerun on the farm costs several minutes of slot wait to reach the same panic.

**Why it is abnormal.** A toolchain crash on one peer is reported as a failure of the change. No source edit can fix it, and a rerun on the farm waits for a slot and hits it again.

**What to do.** Class a compiler panic on a farm peer as a host failure: retry that tier on another host (local or a second peer) before any fixer runs, and name the peer and its toolchain in the report.

Provenance: farm-gate-drops-update-files/gate-fixer-darn-write.md
