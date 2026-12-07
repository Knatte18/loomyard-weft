```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

- **`RecordStatusLine` writes the cache after stamping the ledger.** The due time is now plus half a minute, followed by the line. Pinned by `TestClaude_RecordStatusLineStampsTheLedger`, first subtest (`sessionledger_test.go:208-212`). It checks the exact bytes at `statusline/L1`.
- **A standing cache prints the cached line without running lym.** Pinned by `TestStatusLineCommand_PrintsTheCachedLineUntilItFallsDue/AStandingLinePrintsWithoutLym` (`statusline_integration_test.go:394`). The cache is seeded through the real `writeStatusLineCache`, so the writer's format and the shell reader are checked together.
- **A due, missing or unreadable cache runs lym with the payload unread.** If this broke, the usage reading would be lost. Pinned by the same test's rows `ADueLineRunsLym`, `NoCacheRunsLym` and `AnUnreadableDueTimeRunsLym` (`statusline_integration_test.go:395-397`). The expected `lymRan` output includes the payload byte for byte.
- **The launch command and the writer use the same cache path.** If they differed, the cache would never be hit and lym would run on every refresh. Pinned by literals on both sides:
  - `TestPrepare_ExportsTheResolvedAccount` (`accountenv_test.go:12-14`) and `TestOpenLaunch` via `checkOpenCreelFiles` (`command_test.go:146-148`) expect `&lt;machineDir&gt;/statusline/&lt;session id&gt;` in the command.
  - `TestClaude_RecordStatusLineStampsTheLedger` (`sessionledger_test.go:208`) expects the writer to use the same literal path.
- **Pruning a launch's ledger entry removes its cache and keeps a live launch's cache.** Pinned by the pruning subtest of `TestClaude_RecordStatusLineStampsTheLedger` (`sessionledger_test.go:230-234`).
- **The operator session's status line, through `operatorStatusLineArgs` and `OperatorLaunch`, uses the same path.** No test calls either function. That gap was already there before this diff, and the shared `statusLineCommand` is pinned through `Prepare` and `OpenLaunch`, so a break here costs only the cache hit, never data. It is not a critical behaviour, so no finding.
- **The `claude statusline` verb's changes in `claudecli` (stencil seed skip, resolving the working directory once).** No new test. A break would not land wrong data, so no finding.

**Narrow or redundant tests:** none. The one new test function covers a behaviour no other test covers: the built shell command run under `sh` against the cache. It belongs in tier1 because it spawns `sh`, and its rows share one table. The other changes are assertions added to tests that already existed.

**Findings:** none.

Tool calls:
1. Searched for tests of `operatorStatusLineArgs` and `OperatorLaunch`, and for the status line test functions, to check whether the operator launch path is tested. My context held no test list for it.

No throwaway repositories created.
