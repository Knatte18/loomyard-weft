```yaml
lens: fix-code-consistency
outcome: reported
```

Fork lens: fix-code-consistency. I checked that the change set agrees with its siblings and that each set-premise finding covers every member of its set.

**Unchecked sets**
- F8: the fixer disputed it and reverted the change, so I did not rerun its search for Dirs builders.

**Findings**

1. LOW: `internal/hubreconcile/doc.go:12` (Stamp and lock section) still names only an absent repo default as making the stamp stale.
   - It reads: "an absent or unreadable stamp counts as stale, as does a per-worktree module whose repo default is absent."
   - F5 changed this rule in `configAwaitsWalk` (walk.go) and in `Ensure`'s doc (hubreconcile.go): a per-worktree file in the prime's anchor now makes the stamp stale too.
   - This package-doc twin was left as it was.

2. LOW: three docs still give uncommitted changes as the only reason a prime file is held back.
   - `internal/hubreconcile/doc.go:41`: "So does a prime config file whose fold into the board's file uncommitted changes held back".
   - `internal/hubreconcile/doc.go:105-107`: "So does a prime file with uncommitted changes … the walk then leaves the stamp stale."
   - `internal/hubreconcile/decide.go:21` (`walkOutcome.foldDeferred`): "uncommitted changes held it back, or the commit of its removal failed."
   - F3 and F4 added two more reasons: a prime file that does not parse, and a beam.yaml whose account number waits for its letter.
   - The fixer updated `primeFold.deferred`, `foldPrimeConfig`, `walkHub` and `reconcileHubWide` to name these, but not these three twins.

3. LOW: `internal/hubforge/hub.go:244` (the `PrimeRecords` doc) still says "To seed config, use h.WeftBase with hubforge.SeedConfig instead."
   - After F6, `SeedConfig`'s own doc says the prime loads that file only once a walk folds it.
   - Config the prime reads now goes through `SeedBoltConfig`, so this pointer steers readers to the wrong helper.

**Search reruns**
- **F1:** production writers of the worktree layer are `configcli.go:170` and `dobbyengine/reinterpret.go:428`. The first sits behind the prime refusal, and the second rewrites only a file that already exists, as the review noted. `CommitAnchoredPaths` callers commit records outside config, apart from `clone.go:139`. That site is the branch's own clone seed, which the first walk folds, and this fix set does not touch it.
- **F6:** some tests write config straight into an anchor instead of through `SeedConfig`. All but one write into standalone temp anchors, where the prime rule does not apply. The exception is `hubgeom/engineworktree_integration_test.go:67`, which writes a prime beam.yaml; it is outside F6's set and the hubgeom tier1 run passed. The `orchcli` refusal test is covered by the fixer's extra change.
- **F2:** no other default-layer skip of per-task values remains in `dobbyengine` or `configcli/hubwide.go`, and no doc still claims the Bolt beam.yaml goes unchecked.

No throwaway repositories created.

**Tool calls**
- Grep for tests writing config into an anchor: the F6 set beyond `SeedConfig` callers was not in context.
- Grep for production `LayerWorktree` writers and `CommitAnchoredPaths` callers: needed for F1's set of other writers.
- Grep of `hubreconcile` doc.go, docs/overview.md and the hold-reason wording: to find twins of the changed docs.
- Read of the doc.go and decide.go spans: to quote the stale twins.
- Grep for other default-layer skips and docs claiming the Bolt file goes unchecked: needed for F2's set.
