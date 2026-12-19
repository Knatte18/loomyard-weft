```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the Goal points of the board entry.

**Decisions (from `## Goal`; the record has no `Added after Discussion` entries)**
- G1: add a deferred recover to every goroutine the batten and shed pass path starts.
- G2: after a recovered pass panic, halt that run with a mark the probe tick does not re-pass.
- G3: re-exec the dobby once no other pass is in flight, so the panicked pass's locks are freed.

**Per change**
- C1: new `internal/gopanic` (`Go`, `WithCatcher`), its tests and leaf test, the `docs/overview.md` row and the `pattern/PATTERN-leaf-packages.md` section. Traces to G1; the doc and pattern edits are forced by the new leaf.
- C2: `RunPassInProcess` runs the pass through `gopanic.Go` with a catcher, ends the context and returns at once on a panic. Traces to G1.
  - `keepUnregister`/`end` and the `ended` flag in `battencli/inprocess.go` are forced by the early return, so a record registered after the return is still removed.
- C3: `stopOnCancel`, `spawnLoop` and `watchDirectory` start their goroutines through `gopanic.Go(ctx, …)`. Traces to G1.
  - Forced edits: the integration test's call to `spawnLoop(context.Background(), …)` and the shedverbs import allowlist, which carries a `Loosened-Check:` trailer.
- C4: `PassExitPanicked = 84` replaces `passPanicExit = 2`. Forced by G2, since the dobby reads a panic by its exit code beside the other pass codes. The comments in `beamcli/dobbypass.go` and `dobbyengine/loop.go`'s `Deps.SpawnPass`, and the comment lines in `battencli/cli.go`, are forced too.
- C5: G2, the halt itself.
  - The `RunState.PassPanic` mark and the `passExited` case.
  - `panicHalt` and `settlePanicHalts`, with their baseline lift.
  - The `drivePasses` guard and the `resumeParkedRuns` guard.
  - The lift mechanism is not named in the Goal, but a halt with no lift would strand the run, so it counts as forced by G2.
- C6: G3, the re-exec.
  - `Deps.Reexec` and `selfexec.Watcher.Reexec`, with the `selfexec/doc.go` line.
  - `reexecWhenIdle`, which absorbs the old in-loop binary check, `reexecForPanic` and `owePanicReexec`.
  - `reexecOwed` in `passesHeld`, which holds first passes and resumes so that "no other pass in flight" is reachable.
  - The `holdReexec` wiring in `beamcli/dobbydeps.go` and the failed re-exec notice.
- C7: the new subtest in `passes_test.go` and the `Reexec` subtest in `selfexec_test.go`. Forced, as tests of C5 and C6.

**Per decision**
- G1: C1, C2, C3. Partly built; see the finding below.
- G2: C4, C5.
- G3: C6.

No unrequested scope found: every change traces to a Goal point or is forced by one.

**Findings**

1. Severity MEDIUM, class `scope`.
   - Location: `internal/battencli/codetipsettle.go:57`, and the change description's first design decision.
   - Summary: G1 asks for a recover on every goroutine the pass path starts, but goroutines the in-process pass starts inside shared packages stay bare.
     These are `fabricengine`'s origin probes (reached through `FetchPairTips`, which is called here with `context.Background()`, so it could never carry the pass's catcher), plus the creel client, `proc` and `gitexec`.
     A panic in any of them still ends the dobby and every run it drives, which is the defect the entry names.
     The narrowing is the writer's own design decision in `_lym/landing/summary.md`, and no ruling or `Added after Discussion` entry records it.
     The board entry's `touches` lists `internal/fabricengine`.
   - Evidence: `codetipsettle.go:57` reads `return fabricengine.FetchPairTips(context.Background(), pair)`.
     The summary's design-decision paragraph reads: "Goroutines inside shared library packages (`proc`, `gitexec`, `fswatch`, `fabricengine`'s origin probes, the creel client) are left as they are".
   - Fix: wrap those goroutines too, threading the pass context to them, or defer to the run's parent for a ruling on the narrowing.

Tool calls: none. I made no throwaway repositories.
