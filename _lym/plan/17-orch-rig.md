# Card 17 — orch-rig

**Create:**
- `plan:internal/orchengine#watchEnv.withCompaction` -> `func (e *watchEnv) withCompaction() *watchEnv`
- `plan:internal/orchengine#watchEnv.withSoftTrigger` -> `func (e *watchEnv) withSoftTrigger() *watchEnv`
- `plan:internal/orchengine#watchEnv.withRestarts` -> `func (e *watchEnv) withRestarts() *watchEnv`
- `plan:internal/orchengine#watchEnv.stoppedAtUsageLimit` -> `func (e *watchEnv) stoppedAtUsageLimit() *watchEnv`

**Edit:**
- `internal/orchengine#watchEnv`
- `internal/orchengine#newCompactEnv`
- `internal/orchengine#newSoftEnv`
- `internal/orchengine#restartEnv`
- `internal/orchengine#newRestartEnv`
- `internal/orchengine#restartEnv.stopOnLimit`
- `internal/orchengine#limitedWatchEnv`
- `internal/orchengine#watchEnv.compactFocus`
- `internal/orchengine#watchEnv.finishNote`
- `internal/orchengine#watchEnv.reachCompacting`
- `internal/orchengine#watchEnv.landBoundary`
- `internal/orchengine#watchEnv.landBoundaryFollowedBy`
- `internal/orchengine#watchEnv.assertCompactCalls`
- `internal/orchengine#assertIdleWithHoldReleased`
- `internal/orchengine#pauseGrace`
- `internal/orchengine#watchEnv.pauseHub`
- `internal/orchengine#watchEnv.resumeHub`
- `internal/orchengine#watchEnv.pauseRecord`
- `internal/orchengine#watchEnv.orchMarker`
- `internal/orchengine#watchEnv.callCount`
- `internal/orchengine#watchEnv.orchSessions`
- `internal/orchengine#assertPauseLogs`
- `internal/orchengine#watchEnv.assertRefusals`
- `internal/orchengine#restartStrand`
- `internal/orchengine#seedStencils`
- `internal/orchengine#testRolePath`
- `internal/orchengine#testNoteTemplatePath`

**Uses:**
- `internal/orchengine#newWatchEnv`
- `internal/orchengine#fakeCreel`
- `internal/orchengine#TestSeamInvariants_AllowlistOnly`
- `internal/orchengine/doc.go`

**Intent:**
Make `internal/orchengine/watcher_test.go`'s `watchEnv` and `internal/orchengine/fakecreel_test.go` the package's one rig (D3), the narrower environments folding into it as options.

- First, before any card changes the package's tests, run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/orchengine -out .scratch/test-redundancy-test-cut-cli-misc.md` from the repository root, the overview's `## Shared Decisions` command.
  It is the package's before-cut report, taken while every test still stands, since card 18 deletes tests before the cut card runs.
  Its stderr line `redundancy: github.com/Knatte18/loomyard/internal/orchengine (<n> tests)` and its candidate list are the evidence; the file is not committed.
  When the command fails or is refused, the card names the failure in its report, and the package's deletions go by D5's criteria alone.

- The options are methods on `watchEnv` in `watcher_test.go`, each returning the environment it changed:
  `withCompaction` sets the compact cycle mode, the soft threshold and auto-compaction `newCompactEnv` sets;
  `withSoftTrigger` sets the soft threshold and soft idle `newSoftEnv` sets;
  `withRestarts` wires `WatchRestart` to record each restart and its scripted failure, the fields `restartEnv` adds, which move onto `watchEnv`;
  `stoppedAtUsageLimit` ticks the environment to the usage-limit stop `limitedWatchEnv` reaches.
  `newWatchEnv` keeps its signature, so its many callers do not change.
- `newCompactEnv`, `newSoftEnv`, `newRestartEnv` and `limitedWatchEnv` become one-line calls of `newWatchEnv(t)` and the option, and `restartEnv` an alias-free wrapper over the moved fields, so their callers keep working; card 21 replaces each call with the option and deletes the wrappers.
- The rig's helpers the other test files declare move into `watcher_test.go`, names and bodies unchanged: the compaction helpers of `watcher_compact_test.go`, the pause helpers of `watcher_pause_test.go`, `assertRefusals` of `watcher_replies_test.go`, `stopOnLimit` and `restartStrand` of `restart_test.go`, and the stencil seeders the rig calls from `prompt_test.go`.
  `fakeCreel` stays in `fakecreel_test.go`; `watchloop_test.go`'s `flakySession` and lock helpers drive the loop's own error cap and binary check (D2), and `dobbywatch_test.go`'s fakes drive another seam, so they stay.
- `seam_enforcement_test.go` is untouched (D5).

Bound: the rig adds no new kind of stand-in; the four options set only what the wrappers set today.
No test is added or removed, so the `tier0` run time does not change.

**ImpactSummary:** Test-only inside `internal/orchengine`: four option methods are added and about twenty-five helpers move into `watcher_test.go`; wrappers keep their callers working, no production file changes.
