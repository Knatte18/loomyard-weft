```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes against concrete inputs, including failure paths.

**Per function or branch: the case I ran, and whether the result is correct**

- `configengine.RefusalOfNewerBuild`:
  - Correct for each of these: `dirs.Board=""`; a running build with a zero `Time`; no stamp file; a stamp that does not parse; a stamp with an empty revision; a stamp whose revision equals the running one; a stamp time equal to or before the running time; a stamp newer on both revision and time. Only the last returns `*NewerBuildError`, and `Unwrap` keeps `errors.Is(ErrConfigAbsent)` working through `gatecli.loadGate`.
  - Not correct in one timing case: the stamp is read while the newer build's walk is still running, or after a walk that was skipped. See F1.
- `NewerBuildError.Error`: the message still opens with the wrapped refusal's own "fix it with lym config gate" way forward. See F2.
- `BuildStampPath` against `hubreconcile.StampPath`: both resolve to the Bolt dir through `fabricengine.ConfigDirs` and `Geometry.BoardDir`, so they name the same file. Correct.
- `gateslot.LoadConfig`:
  - A `configengine.Load` error is wrapped with the way forward, then classed. Correct.
  - A decode error that is a `guidedError` keeps its own text, any other gets the way forward, then both are classed. Correct, and the same as before for a same-or-older build.
- `Pool.readLimits`:
  - Nothing kept and the read fails: the same error as before. Correct.
  - `KeepLimits(cfg.Limits())`, then the read fails: returns the kept limits. `Slots` is at least 1, because `LoadConfig` refuses `file.Slots &lt; 1` (config.go:438). Correct.
  - A successful read, then a failing one: falls back to the last good read. Correct.
  - A successful read with `Slots` 0: refused and not stored. Correct.
  - Concurrent readers: atomic pointer, and each stored value is a fresh copy. Correct.
  - The warning names the error, but it fires on every poll attempt. See F3.
- `gatecli.loadGate` and `runTest`:
  - Hub with a present config that fails to load: `loadErr` is set, the refusal line is printed, then the envelope is written. Correct.
  - Hub with the config absent: `loadErr` is nil and no line is printed. Correct.
  - `resolveHub` fails, or the directory is in no git worktree: no line. Correct.
  - Outside a hub with the file absent: no line. Outside a hub with an invalid file: the line is printed. Correct.
  - `cardfixer` drops `loadErr` but still refuses. Correct.
- `ConfigRefusalLine` and `FindConfigRefusal`: a multi-line cause is folded onto one line, a trailing `\r` is trimmed, and a crash line does not match. Correct.
- `verifytree.runAndRecord` and `configRefusalDetail`: ConfigRefused is set only when none of the timeout, crash or memory-pressure marks is set. Detail is "" when the line is absent, the same as before. An unreadable log gives false. `ExitCode` is 1 from `output.Err`. Correct.
- `Result.Unjudged`, `UnjudgedStop` and `UnjudgedAdvice` with ConfigRefused: the new cases are distinct from the existing ones. Correct.
- `landingshed.checkResult` after a ConfigRefused first call:
  - The rerun passes: the pass goes through `rerunTestFailure` unchanged and the failure record is cleared. Correct.
  - The rerun fails a real test: the normal flaky-rerun and fixer path. Correct.
  - The rerun is ConfigRefused again: an Unjudged halt with `LandingStopPrefix`, `halting` true, no failure record written. Correct.
  - The rerun returns an error: the error is propagated. Correct.
  - No flaky sink: still reruns. Correct.
- `loomcli.failedHalt`: `errors.As` finds the error through the `%w` chain (`shuttle: gate: %w` at shuttleengine/wait.go:618, `loomshed: verify gate: read the verify command: %w`). Correct.
- `hubreconcile.StampPath`: the same path as before. Correct.

**Findings**

- **F1. MEDIUM, design. `internal/configengine/newerbuild.go:72` (`RefusalOfNewerBuild`) against `internal/hubreconcile/walk.go:90` and lines 145–188.**
  - Summary: the build stamp is written only after the newer build's whole walk ends, so a refusal during that walk is never classed as build skew.
  - Evidence: `walkHub` commits the hub-wide `gate.yaml` first, in `reconcileHubWide` (walk.go:145). It then reconciles and commits the prime and every pair worktree (walk.go:155–184). `writeStamp(geom.StampPath(), running)` runs only after that returns, and not at all when `skipped` is true (walk.go:85–90). A mid-merge worktree is one reason `skipped` becomes true.
  - Effect: while the pair walk runs, and indefinitely after a skipped walk, `gate.yaml` holds the newer build's values while the stamp still names the older build. Any refusal in that window is returned as a plain refusal. Its way forward is "fix it with lym config gate", and the loom halt is classed `producer-hard-failure`.
  - This is the timing the issues report: the gate call exited 2 s after the config commit landed (decision-record.md:21–23). It hits the in-process `read the verify command` reads of #364 and #366 (loomshed/verifygate.go:111).
  - Fix: record the reconciling build before or together with the hub-wide config write (for example, a second "config written by" stamp written beside `gate.yaml` in `reconcileHubWide`), so the classification does not depend on the walk finishing.
- **F2. LOW, design. `internal/configengine/newerbuild.go:59–61` (`NewerBuildError.Error`).**
  - Summary: a build-skew refusal still names `lym config gate` as a way forward, ahead of the binary way forward.
  - Evidence: `Err` is the output of `withConfigWayForward(err, files, local)` (gateslot/config.go:350, :359). That text carries "fix it with \"lym config gate\" from the prime…", and `Error()` prints it first, followed by "; this refusal is a build skew … way forward: run the step again on the current lym binary".
  - Effect: the message carries two conflicting ways forward. The issue's third point (decision-record.md:31) names that misleading way forward as the defect.
  - Fix: wrap the bare load or decode error in `NewerBuildError`, and leave the config way forward out on the skew branch.
- **F3. LOW, design. `internal/gateslot/pool.go` (the `readLimits` fallback branch).**
  - Summary: the fallback warning is logged on every poll attempt of a slot wait.
  - Evidence: `readLimits` runs at every acquire attempt. Poll defaults to 2 s (pool.go `Poll` doc). The `logger.Warn` call sits unconditionally in the failure branch.
  - Effect: a slot wait held for an hour against a config the running build refuses writes about 1800 identical WARN lines to the trace.
  - Fix: warn once per pool, or once per distinct error, for example with a flag stored beside `kept`.

I created no throwaway repositories.

Tool calls:
1. walk.go lines 140–200 and `runUnderHold`'s capture: when the hub walk writes the stamp relative to the config commit was beyond the manifest's lines.
2. Callers of `buildvcs.StampFlags`: needed to check whether an installed lym can carry a zero commit time, which would disable the classing.
3. `Config.Limits` and the slots validation: needed to check whether a kept limit can carry 0 slots.
4. `fabricengine.ConfigDirs`: needed to confirm that `Dirs.Board` is the same Bolt dir as hubreconcile's `BoardDir`.
5. The shuttle gate error wrapping: needed to confirm that `errors.As` reaches `NewerBuildError` through the halt chain.
