```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced everything that calls, reads, asserts or describes it, and checked each one.

**Per change: what it affects, and whether that is covered**

1. **Separate bounds for `.json` records and `.log` files** (`internal/gateslot/runlog.go` `sweepRunLog`, `pruneRunLog`; the `WriteRunRecord` contract changes from "a record always has its log" to "a log may go before its record").
   - `gatecli/run.go:829` `writeRecord` calls `WriteRunRecord`. Its signature is unchanged. Covered.
   - `gatecli/report.go:80` reads only the records, through `ReadRunRecords`, and they keep their 14 days. Covered.
   - `gatecli/detachfront.go:461` uses `ReadRunRecords` for its cap and only reads records. Covered.
   - `RunRecord.ReusedFrom` and `BlockedBy` (`runlog.go:89-98`) name log paths. `green.go:78-95` and `report.go:165` only carry those names and never open the file. Covered.
   - The verify-log readers (`loomshed/verifygate.go:246`, `redfirstgate.go:248`, `landingshed/verifygate.go:95` and `:322`, `websterengine/verifygate.go:474`, `verifytree/verify.go:535-573`) all read verifytree's own `verify-<n>.log`, not the gate's run log. Unaffected.
   - Docs: `gateslot/doc.go:132-135` was updated. `gatecli/doc.go:421-423` ("so the records outlive the worktree") is still true. Covered.
   - Tests: `gateslot/runlog_test.go` was updated. `gatecli/test_integration_test.go:1273` and `:2216` check only the directory path. Covered.
2. **New exported `SweepRunLog`.**
   - Its callers are `cleanupcli/segments.go:144` and `pruneRunLog`. Covered.
   - It is documented in `cleanupcli/doc.go` and `gateslot/doc.go`. Covered.
3. **New package `internal/buildcache`.**
   - `docs/overview.md` package tree, line 301. Covered.
   - Rules checked: child-processes (spawn logged; `Output` waits), test-isolation (its `TestMain` calls `tmuxkit.Main`; it spawns no git), test-speed (`TestTrim` is tier 1, `TestTrimGoCache` is tier 0 and spawns nothing, one tier per file) and lym-files. All met.
   - Named constants and "no hard-coded choice": **not met.** See finding 1.
4. **New `buildcache` segment in `lym cleanup`, and `segmentsOver` now takes a context.**
   - `cli_test.go` `TestPrimeSegments` was updated, and so was the segment list in `cleanup_integration_test.go`. Covered.
   - The help in `cli.go`, `cleanupcli/doc.go` and `docs/overview.md:826` all name the new segment. Covered.
   - `tools/sandbox/SANDBOX-CORE-SUITE.md:404-407` says "every segment in order" and lists none by name. Covered.
   - No other test anywhere asserts the segment list (`grep` over `internal` and `cmd`). Covered.
5. **The `logs` segment now also sweeps the gate run log.**
   - The help, `doc.go`, overview and the integration test were all updated. Covered.
6. **`GOCACHE` stand-in in the cleanupcli `TestMain`.**
   - It uses `lymtemp.MkdirTemp`, which follows the lym-files temp rule. Covered.
7. **Commit messages.**
   - Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
   - The old `PrunesOnlyFilesOlderThanFourteenDays` row was replaced by a new required bound, not loosened. No finding.
8. **Declared PATTERN changes:** none were declared. Stencils: none changed and none name a segment. No finding.

**Findings**

1. **BLOCKING, design**, `internal/buildcache/buildcache.go:63`.
   - The diff writes the scoper name `"go"` as one more bare literal, the key of the `trims` map.
   - The same name already appears as literals at `internal/gateslot/config.go:73`, `config.go:338` and `internal/gatecli/tiers.go:196`. No named constant for scoper names exists.
   - `PATTERN-code-conventions` treats every existing literal as debt and says a change "never adds another". Its Named constants rule asks for one constant, declared once.
   - Risk: if the scoper is renamed in `config.go`'s validation, `Trim` would report `Skipped` without any error and would stop trimming.
   - Fix: declare the scoper names once (for example exported constants in `gateslot`), then use them in the `trims` map and in `config.go`.
   - Evidence: `pattern/PATTERN-code-conventions.md`, sections "Named constants" and "No hard-coded choice" ("An existing literal … is debt: a change that touches it … never adds another").

2. **LOW, consistency**, `internal/cleanupcli/cli.go:43-44`.
   - The new help row `buildcache  build cache entries…` sets its description two columns to the right of the other rows' column. The continuation line `gate run records and logs past theirs` is indented to a different column again.
   - Evidence: the cli.go hunk in `003-internal-cleanupcli.diff` (lines 438-443 of the combined diff).

Tool calls:
1. `gatecli/doc.go:415-430` and grep of the gatecli and gateslot docs: to check the run-log prose this change might make stale (the manifest had only the line number).
2. grep of `_bolt` specs and stencils, docs, and Go files outside cleanupcli for cleanup segment lists: to find readers of the changed segment set.
3. grep of `.md`/`.yaml`/`.tmpl` files naming `lym cleanup`, and of `"go"` scoper literals in non-test code: to settle the affected docs and the named-constant rule.
4. Read of `tools/sandbox/SANDBOX-CORE-SUITE.md` around its `lym cleanup` mention: to check whether it lists the segments.
5. grep of tests that use `RunLogDir` or `WriteRunRecord` together with aged files or `.log` names, and of `cmd/lym` and `testcover` for buildcache or cleanupcli allowlists: to find tests the new log bound could break.
6. grep of `gatecli/test_integration_test.go` for aging or run-log reads: to confirm that test only checks directory paths.
