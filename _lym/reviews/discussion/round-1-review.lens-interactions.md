```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked the pairs of the record's own decisions that act on the same state.

**Pairs checked**
1. D4's farmserve substrate trim against D5's keep-cited rule: broken.
2. D6's failure-message fold against D6's marker rule and D6's bound: broken.
3. D5's `//testtiming:keep` "marker goes with it" against D6's wiring fold: broken.
4. D3's farmserve rig file (`starthost_test.go`, unix only) against D4's all-OS tier0 serve flow: broken.
5. D3's "separate support files per tier" rule against D3's single farmserve rig: broken.
6. D6's fold of `TestCLITree_EveryCommand` against D5's keep rule and D8's text rule, over PATTERN-cli-cobra's file citation: broken.
7. D7 against its acceptance criterion (the `calls` test counts as proof that each package ran): broken.
8. D2's new production files against D8's file-length ratchet: held.
9. D2's bound (no wait, no deps field) against D8's daemonwakeups list rule and the `test-cut-dobby-batten` risk: held.
10. D2's "rows join the existing test" against D1's acceptance (no more top-level tests, fewer lines): held.
11. D4's drift lock and slot rows against D5's deletion of lower-package re-checks: held.
12. D5's orchcli deletion of orchengine re-checks against D2's orchcli launch-argument move: held.
13. D6's unmarked tier0 wiring table against `main_integration_test.go`'s tier1 dispatch flow: held.
14. D5's keep of `TestOverviewAutonomyTable_MatchesTheRenderer` against D4's beamcli refusal fold: held, since the file is tier0 and not folded.
15. D7's before-measure against the Notes card order: held.
16. The PATTERN-test-only-code constraint against D2's moved functions and D5's export deletion: held.

**Findings**

1. BLOCKING · design · `_lym/discussion/decision-record.md:91`
   - Summary: D4 trims each kept farmserve substrate test to one case of its substrate effect. D5 (line ~118) keeps every cited test under its name. Several cited tests are what backgrounds say hold several separate clauses, so the trim removes cited checks while the name stays.
   - Evidence: `pattern/PATTERN-gate-farm.md`:
     - `TestRunnerNamespacesAndMounts` holds loopback alone and the run's view (lines 24, 27).
     - `TestOwnUserServerConfinesAPeersRun` holds the status-dir mask, the subordinate id, the tmpfs over home and `PATH` alone (lines 30–34).
     - `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` holds the forced command, the `permitlisten` ports and the refusal of an unnamed key (line 60).
     - "the namespace tests hold both" (line 45) and "that package's tests hold" the root refusal (line 42) are cited without a test name, so D5 does not reach them.
   - Evidence: `pattern/PATTERN-lym-release.md:45` cites `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease` for "takes only verified newer", yet D4 moves those decision cases into D2's rows.
   - D8 updates only names the cut removes, so these backgrounds keep crediting trimmed tests with checks they no longer make.
   - Fix: D4 trims a cited test only to the clauses its citations name. D5 also keeps the unnamed citations (gate-farm lines 42 and 45). D8 rewrites a background clause whose check moved into a D2 row so it names that row's test.

2. BLOCKING · design · `_lym/discussion/decision-record.md:135`
   - Summary: D6 sends `TestFileLength_FailuresNameTheFix` to "a row of its guard's self-test" or deletes it as a wording pin. No separate self-test exists, and this test is the only test of `fileLengthFailures`' ratchet rules (cap, grew, shrank, to-cap, gone).
   - Evidence: `cmd/lym/filelength_test.go:102-120` shows the only other test is the guard itself, carrying `//lym:guard` and `//lym:only darn-guards finalize`. `filelength_test.go:122-150` is unmarked and holds the ratchet table.
   - Folding it into the guard moves these cases off every task gate, against line 138's "each case runs under the same gate keys as before". That marker rule covers only a marked test folding in, not an unmarked one folding into a marked test.
   - Deleting it as a wording pin breaks D6's own bound "no guard loses a check" (line ~143). Every want string embeds Go-filled values.
   - Fix: keep `TestFileLength_FailuresNameTheFix` as the guard's self-test. State the fold rule both ways: no test folds into a test whose `//lym:` markers differ.

3. MEDIUM · consistency · `_lym/discussion/decision-record.md:126` with line 137
   - Summary: D5 says a kept test's `//testtiming:keep` marker goes with it. D6 folds several keep-marked tests into one table, and a test can carry only one keep marker.
   - Evidence: keep-marked tests in D6's fold set:
     - `main_test.go:62` `TestRootHookSuppressedUnderTest`
     - `exitcode_test.go:45`, `:91`, `:133`
     - `jsonhelp_test.go:75`
     - `shortcuts_test.go:63`
     - `prerunlogging_test.go:40`
   - Evidence: `pattern/PATTERN-test-speed.md:185` says "Two stacked keeps stay an error".
   - Fix: D6 states how a fold of keep-marked tests carries their reasons: one marker whose reason names what each folded test pins, or those tests stay apart.

4. MEDIUM · design · `_lym/discussion/decision-record.md:71` with D4's farmserve tier0 serve flow (line ~89)
   - Summary: D3 moves the connect-and-lease helpers of `serve_test.go`, `connection_test.go` and `update_test.go` into `starthost_test.go`. Those three files build on every OS; `starthost_test.go` is `//go:build unix`, with a `!unix` sibling. D4's tier0 serve flow then cannot build its test binary off unix.
   - Moving the `_linux` run-lease and polling helpers into a unix file also widens them to non-Linux unix.
   - No gate catches this: `cmd/lym/crosscompile_test.go:66` builds only `GOOS=linux`, with `go build`, not tests.
   - Evidence: `lymnet/farmserve/starthost_test.go:1`, `starthost_other_test.go:1`, and the unconstrained heads of the three files.
   - Fix: D3 names per-constraint rig files (all-OS tier0, unix, linux tier1), or keeps the helpers in files whose build constraint matches every user.

5. LOW · consistency · `_lym/discussion/decision-record.md:77` against line 71
   - Summary: D3's rule that a tier0 rig and a tier1 rig are separate support files contradicts D3's single farmserve rig, which holds both tier0 connect helpers and tier1 run-lease and polling helpers.
   - The stated reason, "so each test file still names one tier", does not hold either: a support file names no tier (`PATTERN-test-speed.md:33`).
   - Fix: split the farmserve rig by tier, as finding 4's split already gives, or drop the rule and its reason.

6. MEDIUM · design · `_lym/discussion/decision-record.md:137` with D5's keep rule (~118) and D8 (line 160)
   - Summary: D6 folds `TestCLITree_EveryCommand` into a new wiring table in an unnamed file. `pattern/PATTERN-cli-cobra.md:27-28` cites `cmd/lym/clitree_test.go` by path as holding the byte cap and "One walk of `newRoot()`", which includes the bare-group and unknown-subcommand checks of `TestCLITree_EveryCommand` (`clitree_test.go:103-135`).
   - D5 keeps only tests cited by name, and D8 updates only text naming a removed test, helper or fixture. Neither covers a test-file path citation, so the background can go stale with no rule catching it.
   - The fold also joins a test that chdirs and cannot run in parallel (`clitree_test.go:101-105`) with parallel wiring tests, and D6 says nothing of the table's parallelism.
   - Fix: D6 keeps the walk in `cmd/lym/clitree_test.go`, or D8 extends to test-file paths a background cites. D6 states that the folded table runs serially, or that the chdir walk stays apart.

7. MEDIUM · design · `_lym/discussion/decision-record.md:214` (acceptance criterion for D7)
   - Summary: D7 and its criterion take "each measuring call's test counts from `lym gate report`'s `calls`" as proof that the tier ran each package. `calls` holds per-call totals only, so it cannot show that any one of the six packages ran.
   - Evidence: `internal/gatecli/report.go`'s `callCounts` holds slug, label, start and discovered/passed/failed/skipped counts, with no package. The proof that does reach each package is the `latest` row's `measured` time and host per package (`report.go` `latestCost`), compared against the call's start.
   - Fix: D7 and the criterion name the per-package `latest.measured`, falling after the measuring call's start, as the proof.

Tool calls: 1. `grep -n` on `decision-record.md`, for the line numbers to cite, which my context held only as text. I created no throwaway repositories.
