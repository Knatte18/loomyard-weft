```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the one added `boardkit.InstallReplay(t)` line in `ALandedPairIsRestoredFromItsArchiveTagAndReadopted`.

**What the change affects, and whether each part is covered**

The change is that the landed-pair subtest now registers the board's Bolt replayer itself, before `ownerPreflight` reaches the origin reconcile and its `runLedger` read.

- **Code it calls:** `boardkit.InstallReplay` (`internal/testkit/boardkit/boardkit.go:24-33`), which wraps `fabricengine.RegisterBoltReplayer` in a `sync.Once` and never restores it. Its doc comment says "a test that reaches a Bolt replay or the ended-set rule calls this first", and the subtest now does. Covered.
- **Parallel siblings in `TestBattenIntegration_GoneTaskWorktree`:** the three table rows, `ARemovedPairBeforeLand…`, `AResumeReconcileRetries…`, `APrefixSet…`, `TaskWorktreePresent…` and `TeardownResumeOverAStrayDirectory…`. They pass with the replayer registered (the full gate runs) and without it (the handler's tier-1 run of the package with every registering test skipped: 158 passed, 0 failed). No test in battencli asserts `ErrReplayerMissing` (grep found none). So making the registration happen earlier changes no sibling's result. Covered.
- **The test's doc comment and file header** (`readopt_integration_test.go:1-2, 100-106`): neither describes how the replayer is wired, so neither is made stale. Covered.
- **fabricengine docs** (`internal/fabricengine/doc.go:489-490`, `boltreplay.go:39-41, 121`): these describe `ErrReplayerMissing` and its way forward, and both are unchanged. Covered.
- **`PATTERN-test-speed`, "Tests run in parallel"** (`pattern/PATTERN-test-speed.md:231-232`): the subtest keeps `t.Parallel`. The registration is an idempotent once-only one that parallel tests share by design (`boardkit.go:25-27`). It is not env, cwd or a shared fixture, so no comment naming that state is owed. `ARemovedPairBeforeLand…` (`readopt_integration_test.go:174-175`) and `cancel_integration_test.go:159-163` do the same. Covered.
- **`PATTERN-test-isolation`, the build-function clause** (`pattern/PATTERN-test-isolation.md:231-234`): the clause binds `hubforge.Registration` build functions, and this is a test body. The registration comes before `hubforge.CopyHub`, so no hub copy is taken after a process-global seam. Covered.
- **`PATTERN-test-stand-ins` and `PATTERN-test-only-code`:** no stand-in and no new function. Not touched.
- **Commit message and trailers** (`e455183f8`): the `Root-Cause:` trailer names the missing `boardkit.InstallReplay` call, which is the defect the line removes. No `Pattern-Departure:` or `Loosened-Check:` trailer is needed, since nothing departs and no assertion is loosened. Covered.
- **Declared PATTERN changes:** the directive declares none. Nothing to land.
- **Stencil wording:** no stencil is touched. Not applicable.

**Findings:** none.

Tool calls:
1. `pattern/PATTERN-test-speed.md:225-240` and a grep of the trailer rules. My context held only the grep line for the parallel clause, not the section around it, and I needed it to judge whether a once-only registration under `t.Parallel` owes a comment.
