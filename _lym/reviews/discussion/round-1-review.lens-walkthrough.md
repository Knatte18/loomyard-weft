```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran one concrete case through each decision's mechanism, end to end.

**Decisions walked**
- D1: `cmd/lym`, fold only, judged under acceptance D1 ("each but `cmd/lym` has fewer test lines"). Purpose met.
- D2, case 1: `internal/driftengine`'s "capture meta directory's placement". Purpose not met: the rule is already the pure one-liner `metaDirFor`, so there is nothing to move.
- D2, case 2: `internal/orchengine`'s trigger choice. Purpose not met: the tests reach it at tier0 through `watchEnv.tick()` over in-memory fakes, not through a hub, a process or a loop.
- D3: `lymnet/farmserve`'s rig takes `pipeDial`, `callerPair` and `awaited`. Purpose not met off unix.
- D4: `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`, trimmed to "one case of its substrate effect". Purpose not met: the trim breaks what `pattern/PATTERN-gate-farm.md` cites the test for.
- D4: `TestRunnerNamespacesAndMounts`, trimmed the same way. Held: it is already one command run with every cited assertion in it.
- D5: the `//testtiming:keep` carry, taking `cmd/lym/exitcode_test.go`'s three kept tests into D6's one table. Purpose not met.
- D6: `TestFileLength_FailuresNameTheFix` becoming "a row of its guard's self-test". Purpose not met.
- D6: `TestCLITree_EveryCommand` folding into a table beside parallel wiring tests. Held only if the table runs serially: the test calls `t.Chdir`. Not a finding.
- D7: the before measurement, a `--no-carry` tier1 call followed by `lym gate report --slug`. Purpose partly not met: `calls` cannot show that each package ran.
- D8: `internal/orchengine/watcher.go`, whose ratchet entry is 1153, shrinking after D2's move. Purpose met.

**Findings**

1. MEDIUM · design · decision-record.md D3, `lymnet/farmserve` bullet
   - Summary: D3 makes `lymnet/farmserve/starthost_test.go` the rig. That file is `//go:build unix`. The connect-and-lease helpers it would take (`pipeDial`, `callerPair`, `awaited`) are used by `serve_test.go`, `connection_test.go` and `update_test.go`, which have no build constraint. After the move those three files no longer compile on a non-unix OS, and `starthost_other_test.go` declares only `serveFarmMode`.
   - Evidence: `lymnet/farmserve/starthost_test.go:1`; `lymnet/farmserve/starthost_other_test.go:8`; `lymnet/farmserve/serve_test.go:69`; `lymnet/farmserve/connection_test.go:76`; `lymnet/farmserve/update_test.go:34`.
   - Why no gate catches it: `cmd/lym/crosscompile_test.go:66` builds only GOOS=linux and builds no test.

2. MEDIUM · consistency · decision-record.md D4, `lymnet/farmserve` `tier1` bullet, against D5's Kept list
   - Summary: D4 trims each sshd test to "one case of its substrate effect". `TestAPeersLoginIsHeldToItsForcedCommandAndPorts` runs several logins against one sshd: a shell command refused, an unnamed key refused, the approved key as another account refused. `pattern/PATTERN-gate-farm.md` cites this test for the forced command, the `permitlisten` ports and the refusal of an unnamed key. A one-case trim drops clauses the background says it holds, while D5 keeps the test only "under its name".
   - Evidence: `lymnet/farmserve/sshd_integration_linux_test.go:130`, `:194` and `:200`; `pattern/PATTERN-gate-farm.md:60-61`.
   - Fix direction: cited tests keep every case their background names. D4's one-case trim applies only to uncited tests.

3. MEDIUM · design · decision-record.md D6, failure-message bullet
   - Summary: D6's own example, `TestFileLength_FailuresNameTheFix`, is the only test of `fileLengthFailures`' cap and ratchet rules. Each row asserts a full message with Go-filled numbers. There is no separate guard self-test: the guard `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` carries `//lym:only darn-guards finalize`.
   - Effect: making the test "a row of its guard's self-test" moves an unmarked test into a marked one, so its cases leave every task gate. That breaks D6's own aim that each case runs under the same gate keys as before. D6's marker rule bounds only marked tests folding into marked ones, so nothing stops this. Reading it as a wording pin deletes the rule's only test instead.
   - Evidence: `cmd/lym/filelength_test.go:102-104` and `:122-145`.

4. MEDIUM · consistency · decision-record.md D5 ("its marker goes with it") against D6's wiring fold
   - Summary: D6 folds the tests of `main_test.go`, `exitcode_test.go`, `jsonhelp_test.go`, `shortcuts_test.go` and `prerunlogging_test.go` into one table. Those files hold seven `//testtiming:keep` tests, three of them in `exitcode_test.go`. Carrying each marker onto the one folded test stacks several keeps, which `PATTERN-test-speed` makes an error. Dropping them breaks D5.
   - Evidence: `cmd/lym/exitcode_test.go:45`, `:91` and `:133`; `cmd/lym/main_test.go:62`; `cmd/lym/jsonhelp_test.go:75`; `cmd/lym/shortcuts_test.go:63`; `cmd/lym/prerunlogging_test.go:40`; `pattern/PATTERN-test-speed.md:185`.

5. MEDIUM · design · decision-record.md D7 and its Review acceptance criterion
   - Summary: D7 takes proof that each package ran from "each call's test counts in the report's `calls`". A call's counts are totals for the whole call (`callCounts` has discovered, passed, failed and skipped, and no package field), so they cannot show that the tier ran each of the six packages. The evidence that does exist per package is each package's `latest` entry in `package_costs`, through its `measured` time and `host`, read against the call's start.
   - Evidence: `internal/gatecli/report.go`, the `callCounts` struct (about line 575) and `latestCost` (about line 500).

6. LOW · design · decision-record.md D2, the `internal/driftengine` and `internal/orchengine` family lists
   - Summary: the input D2's criterion needs does not hold for two listed families.
     - "The capture meta directory's placement" is already the pure `metaDirFor`.
     - "The usage-limit choice" is already the pure `recordUsageLimit` over `State`.
     - Every `internal/orchengine` test is `tier0` and drives `Watcher.Tick` through `watchEnv` fakes, so no listed orchengine rule is reached "only through a real hub, a spawned process, git or a watcher loop".
   - Effect: D2's own "pure already ... does not move" clause removes these families. For the orchengine families the decision should either give its actual criterion for moving them or drop them.
   - Evidence: `internal/driftengine/paths.go:97`; `internal/orchengine/usagelimit.go:28`; `internal/orchengine/watcher_test.go:224` and `:297`.

**Tool calls**
1. `lymnet/farmserve/namespace_integration_linux_test.go` cases, `probe_integration_linux_test.go` cases, and which test files use `callerPair`, `pipeDial` and `awaited`. Context had the test names, not their cases or which files use those helpers.
2. `lymnet/farmserve/sshd_integration_linux_test.go` cases and the probe table names. Context had only the test's name, not how many logins it checks.

I created no throwaway repository.
