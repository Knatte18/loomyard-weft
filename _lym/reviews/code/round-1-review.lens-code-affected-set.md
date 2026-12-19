```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: check what the diff's changes force outside the lines it touches.

**Per change: the affected set I found, and whether the diff covers it**

- **`RunPassInProcess` returns `dobbyengine.PassExitPanicked` (84) in place of the removed `passPanicExit` (2).** Readers: `spawnPass` and its doc at `beamcli/dobbypass.go:48`, the `Deps.SpawnPass` doc at `loop.go:145`, the battencli verb doc at `cli.go:121-122`, `collectExits` and `passExited`. No test or doc asserts exit 2 for an in-process pass; the only "exit code 2" hits are unrelated. Covered.
- **`spawnLoop`, `watchLoopFiles` and `watchDirectory` now take a ctx.** Callers: `runUntilStop` in `loopwait.go`, `waitLoopEnvelope`, and `loop_unix_integration_test.go`, which the diff updates. Covered.
- **shedverbs imports `gopanic`.** The allowlist in `seam_enforcement_test.go` is updated with a reason comment, and commit d478e8ce carries a `Loosened-Check:` trailer for it. Covered.
- **New leaf package `internal/gopanic`.** `docs/overview.md` gets an entry, and `pattern/PATTERN-leaf-packages.md` gets a section. The `PATTERN.md` entry's one-line text needs no change, and this round declares no PATTERN changes. Covered.
- **New `Deps.Reexec` seam.** Wired at `dobbydeps.go:456` and wrapped by `holdReexec` at `:595`. The other `CheckBinary` users (viewcli, slackcli) build different deps, so they need nothing. Covered.
- **`selfexec.Watcher.Reexec`.** `selfexec/doc.go` is updated. Covered.
- **New state key `RunState.PassPanic` (`pass_panic`).** No doc or fixture lists the state keys: a search of docs, pattern and PATTERN.md for `failing_pass_count` found nothing. Covered.
- **Pass hold extended to a panicked pass.** The `tick` doc and the `passesHeld` comment are updated. Not covered: the `spawn` doc, the `startReady` doc and the package doc (findings 1–3).
- **Halt of a panicked run, and the re-exec when idle.** The `passpanic.go` file header, the `drivePasses` doc and the `resumeParkedRuns` doc are updated. Not covered: the package doc (finding 3).
- **Commit trailers.** Both main commits carry `Root-Cause:`, and the `Loosened-Check:` trailer is on d478e8ce. Judged under the rubric's "Commit messages and departures": no finding from this lens.

**Findings**

1. **LOW · consistency · `internal/dobbyengine/passes.go:568-570` (`spawn` doc).**
   The doc still says "While a replaced binary holds the passes it starts none". `d.passesHeld` is now also set by `owePanicReexec` (`passpanic.go:97`) and by `tick` (`loop.go:881`), so the doc names only one of the two holds.
   Evidence: `passes.go:571-572`, `loop.go:881`.
2. **LOW · consistency · `internal/dobbyengine/starts.go:159` (`startReady` doc).**
   The doc says "Nor does it while a replaced binary holds the passes". The hold at `starts.go:164` (`if d.passesHeld`) now also holds starts after a panicked pass, which the doc does not say.
   Evidence: `starts.go:159-166`, `loop.go:881`.
3. **LOW · consistency · `internal/dobbyengine/doc.go:49` (package doc, "The loop" list).**
   The package doc says only "Between ticks the binary check re-execs onto a changed lym binary once no pass is in flight". It says nothing of the re-exec a panicked pass owes. The passes section (around `:70-73`) does not list the panic halt among the things that keep a run from getting a pass.
   Evidence: `doc.go:49`, `doc.go:70-73`, `passpanic.go:1-6`.

**Tool calls**

1. Grepped docs, pattern and PATTERN.md for the state-record key, the leaf entry, the shedverbs callers of the changed signatures, and dobby re-exec mentions: my context did not hold who else reads these.
2. Grepped `dobbyengine/doc.go` for hold, first-pass and resume wording, and the battencli and beamcli docs for in-process mentions: I had read only lines 1-70 of `doc.go`.
3. Read `dobbyengine/doc.go:68-80` and `:140-155` to check the halt and first-pass wording.

I created no throwaway repositories.
