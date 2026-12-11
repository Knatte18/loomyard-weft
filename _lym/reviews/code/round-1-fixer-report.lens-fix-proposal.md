Lens fix-proposal: each proposal the fixer applied as proposed was challenged. No BLOCKING issue and three smaller ones.

1. MEDIUM, F3 reorder in `failReflection`. The reviewer's order is retry update, then stop strand, then clear record.
   - Case: the retry write succeeds and `d.clearReflection()` fails. The record stays in flight and `StrandGUID` is already stopped.
   - Result: the next tick reaches `failReflection` again, and `count` increments `Failures` a second time for one attempt. That doubles the backoff.
   - Evidence: the changed `failReflection` runs `state.UpdateJSON(retryPath, retryLock, count)` before `d.clearReflection()`. Nothing marks the attempt as already counted.
   - What the fix gives up: the old order lost a count when the retry write failed. The new order over-counts when the clear fails. The review asked for this order, and the over-count is the lesser harm.

2. LOW, F4 `readReflection` and the retry read in `prepareReflection`. Each undecodable read logs a Warn on every tick.
   - Case: the file is garbage and the run threshold is not met, or the model is empty, so `prepareReflection` returns nil. No write happens, the file stays undecodable, and the Warn repeats every tick.
   - Evidence: the `ErrDecode` branches in `readReflection` and `prepareReflection` log and return. Only a later record or retry write replaces the file. `readKeptAgents` logs the same way each call, so the review proposed the same pattern.
   - Second case: a partially written in-flight record reads as absent. `prepareReflection` can then start a second agent while the first still runs, because nothing reaches its strand. This needs a non-atomic write, so it is unlikely.

3. LOW, F1 wiring in `dobbyFrictionReflectDeps`. When `loom.friction.timeout_min` is 0, `Config()` now also loads the shuttle config.
   - Case 1: that load fails. `prepareReflection` returns the error on every tick, even when `Model` is empty, which used to start nothing without an error.
   - Case 2: `shuttle.run_timeout_min` is itself 0. The resolved `TimeoutMin` is 0, so `cfg.TimeoutMin < 1` starts nothing, silently and with no log line. The operator sees no reflection and no reason.
   - Evidence: `internal/beamcli/dobbyagents.go` `shuttleCfg.RunTimeoutMin` is assigned without a check. `internal/shuttleengine/config.go:54` says 0 means the deadline equals the start.

Tool calls made: none. The context already held every changed file.
