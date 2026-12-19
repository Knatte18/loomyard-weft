```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked test seams and tier tags, doc text the card makes false, and whether the card can pass its own gate from the state the cards before it leave.

**Per card, each invariant checked:**
- **Card 1:**
  - Held: `rig_test.go` is a support file with no test and no tier, so the tier0 purity scan skips it (`cmd/lym/tierpurity_test.go:7`).
  - Held: `setGateKey` builds off Linux, since it only uses `configengine`, `fabricengine`, `gateslot` and `hubforge` (`farm_integration_linux_test.go:71-76`). On a non-Linux build it is an unused function; vet and the compiler accept that.
  - Held: the farm helpers move between two `_linux` files with the same constraint.
  - Held: no doc, PATTERN or background text outside the two packages names a moved helper (repo grep, empty).
- **Card 2:**
  - Held: `internal/gatecore/scope_test.go` is package `gatecore_test` (line 4), matching the card's glyph.
  - Held: the `gatecore` `doc.go` already covers "a call's scope shares" (`internal/gatecore/doc.go:2`).
  - Held: the baseline raise runs after the test is written and before the gate.
  - Count mismatch: the new table adds one top-level test and one `Run` loop. The count rises by two, not the one the overview states; see finding 4.
- **Card 3:** held. There is no doc text and no count change.
- **Card 4:**
  - Held: the rows that call `t.Setenv` run serially under a parent that never calls `t.Parallel`, which Go allows.
  - Held: no outside text names `targetlist_test.go` or `targetpath_test.go`.
- **Card 5:** held. No outside text names `junit_test.go`.
- **Cards 6 and 7:** held.
- **Card 8:**
  - Broken: the build constraint is dropped; see finding 1.
  - Broken: a file header is made false; see finding 3.
  - Held: no outside text names the removed files.
- **Card 9:** held. The throttle row is serial and its parent is not parallel.
- **Card 10:** broken. Two file headers are made false and one file's fate is unstated; see finding 2.
- **Card 11:**
  - Held: no outside text names a deleted test.
  - Not a gate block: card 11 names `TestPlacement` (card 9) and lists only card 8 under After. Webster runs cards in number order, so its gate still passes.
- **Card 12:** held.
  - Every caller of `landedRun` and `landedRunWith` is in the card's list: `tapestryRun` (`cost_test.go:79`), `stopRun` (`timing_test.go:171`), `TestCompute_Weeks` (`weeks_test.go:155`), `TestComputeTiming` and `TestComputeCostPerRun`.
  - `motifRun` does not call either one.
- **Card 13:** held. Card 13 updates the `//testtiming:keep` reason of `TestLandingJoiner_HoldsNoParsedBoard`, which names a deleted test (`landings_test.go:576`).
- **Card 14:** held.

**Findings:**

1. **MEDIUM, class design, `_lym/plan/08-narrow-tier1-steps.md`.** Card 8 moves the bodies of `TestExitCodeOf` and `TestRunTierStrayFiles` into `TestGateTest_LiveFlowsOverOneHub`. Their source files are `//go:build !windows`, and the destination file has no build constraint. The card plans a skip only for `TestRunInvocationsCoveredTierShares`, so both steps would compile into Windows builds and run there.
   - Evidence: `internal/gatecli/exitcode_integration_test.go:1` and `:31-38` run `sh -c "kill -SEGV $$"`.
   - Evidence: `internal/gatecli/strayfiles_integration_test.go:1` and `:5` ("The tier command is a POSIX shell, so the file is left out of the Windows build").
   - Evidence: `test_integration_test.go:464` and `:1231` guard by `runtime.GOOS` itself.
   - Fix: give both steps a `runtime.GOOS == "windows"` skip on the step's own `t`, or keep them in their own `!windows` file.

2. **LOW, class consistency, `_lym/plan/10-farm-tier1-flows.md`.** Card 10 moves `TestAnOwnUserRunnerTakesRunsOverThePeerLink` into `TestPeerLinkFlows` in `farmpeerlink_integration_linux_test.go`. It does not say what becomes of `farmlink_integration_linux_test.go`.
   - That file would be left holding only `requireSubordinateIDs` (line 46), under a header that says it "checks the relay an own-user runner reaches a sender's hub through" (line 1).
   - The destination's header says it "checks, on one live farm, which gate runs reach it under the peer link" (line 1), which leaves the own-user flow out.
   - Fix: state where `requireSubordinateIDs` goes and what happens to the file, and update both headers.

3. **LOW, class consistency, `_lym/plan/08-narrow-tier1-steps.md`.** The header of `test_integration_test.go` (lines 1-7) describes broad live flows over one shared hubforge hub, whose steps run in turn because they share a hub. Card 8 adds steps that build their own repository or worktree, such as the `TestExitCodeOf` child processes. The header no longer describes the file, and no card lists it.
   - Fix: card 8 updates that header.

4. **LOW, class consistency, `_lym/plan/00-overview.md` (Shared Decisions, "test counts only fall") and `_lym/plan/02-tier-share-rules.md`.** `TestDecideFilteredShare` adds one top-level test and one subtest loop. Counted the way `internal/testreach` counts, `internal/gatecore` rises by two, not one.
   - Evidence: `internal/testreach/testcounts.go:18-21` and `:42-49`.
   - Fix: state +2, so the raise and the change description say the same.

No throwaway repository created.

Tool calls:
1. Grep of production, doc and pattern text naming removed tests, files and helpers. The manifest had no D8 search.
2. `gatecore/scope_test.go` package clause, the functions enclosing the `landedRun` callers, and the tierpurity support-file rule. These were not in the manifest.
3. Grep of every file outside the two packages for removed file paths and test names, to catch scans and allowlists. Not in the manifest.
4. `gatecore/doc.go`, `gatecli/doc.go` filter text, and the headers of the farmpeerlink, farmlink and farmrun test files. Needed for the doc-text check and not in the manifest.
