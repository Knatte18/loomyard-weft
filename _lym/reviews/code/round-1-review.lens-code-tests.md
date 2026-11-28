```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. `withTimeoutMin` caps a poll that ran more than one poll past its wait at that wait, so suspended time is not counted. Pinned by `TestWithTimeoutMin/ASuspendBetweenTwoPollsKeepsTheTimeLeftOnTheBound` (tierrun_test.go:361). Without the cap the context ends after one poll, so the loop that reads two polls blocks. The row then fails by hanging until the test timeout, not with a clean error.
2. A poll late by less than one poll counts in full. Pinned by `APollLateByLessThanAPollCountsInFull` (tierrun_test.go:367), which asserts the 6s last wait.
3. The boundary of the cap, `step &gt; wait+timeoutMinPoll` (tierrun.go:262). Not pinned: no row has a step of exactly wait+poll, so changing `&gt;` to `&gt;=` passes every row.
4. The first reading. `wait` starts at 0, so a first reading above `timeoutMinPoll` counts as 0. Not pinned: every row's first reading is at most 1s.
5. A monotonic reading past the bound ends the context with `errTimeoutMinPassed`. Pinned by `TheLastPollWaitsOnlyWhatIsLeft` (tierrun_test.go:376).
6. The bound keeps the context open and polls `timeoutMinPoll`. Pinned by `ABoundNotYetPassedKeepsTheContextOpen` (tierrun_test.go:371).
7. `elapsedSinceNow` reads the monotonic clock only. No row; it is a one-line wrapper over the real clock, so no finding.
8. The build timeout and the `--copies` prebuild bound get the same clock change through the shared function. Pinned by rows 1 to 6; `TestRunBuildTimeout` still covers the build bound.
9. `isMarkedCall` now holds with explicit targets, so a marked key keeps its scope beside them. Pinned by the `--gate upkeep ./heldpkg` row (scopes_integration_test.go:624). The old code produced `-skip ^(TestLandingGuard)$` there.
10. `markedInTargets` narrows to an exact package. Pinned by line 624.
11. `targetNamesDir` with `./...` at the module root (`base == "."`). Pinned by line 625.
12. `targetNamesDir` with `/...` below the root, the `strings.HasPrefix(dir, base+"/")` branch (only.go:162). Not pinned.
13. `targetNamesDir` refuses a target that is not a relative path, such as an import path or a bare `heldpkg` (only.go:154). Not pinned.
14. A partial prefix such as `./held` must not name `heldpkg` (the `base+"/"` guard). Not pinned.
15. Several targets where only some name a marked package: the call keeps the matched ones and says nothing about the rest. Not pinned.
16. Targets that name no marked package refuse the call, and the refusal names the way forward. Pinned by line 626, which checks the substrings `no package that ./lib names`, `way forward` and `lym gate test --tier &lt;its tier&gt;`.
17. A narrowed marked call runs a marked tier1 test under tier1. Pinned by line 647 (`bothTiers`).
18. A narrowed marked call under `-C` scans and matches relative to the `-C` module. Not pinned: the only `-C` row (line 627) uses the `finalize` key, whose scope is not `marked`.
19. A listing failure now refuses a marked call with targets, through `isMarkedCall` in `withOnlyTests` (only.go:49); before, such a call warned and went on. Not pinned: the unlistable-module row near the end of the subtest calls `--gate upkeep` with no targets.
20. `gateKeyRefusal` refuses `--copies` beside a marked key. Pinned by `TestRunTierCopies/KeyOfScopeMarkedIsRefused` (copies_test.go:152).
21. Explicit targets still replace the scope of a key that is not `marked`. Pinned by the `finalize -C nested .` row (line 627).
22. The darn stencil step, doc.go and cli.go help text: static prose, exempt.

**Rows that existed at the base and changed (Loosened checks)**

- The old `--gate upkeep ./heldpkg` assertion pinned the replacement behaviour that the board entry asks to change. It is rewritten to the new behaviour, not loosened.
- The removed `TestWithTimeoutMin` rows pinned the wall clock ending the bound, which the fix removes on purpose.
- The removed row's other half, a monotonic reading past the bound ending the context, is still pinned by `TheLastPollWaitsOnlyWhatIsLeft`.
- `ABoundNotYetPassed` changed its reading from 1m to 1s. With the first-poll cap (behaviour 4) both inputs give the same polls, so it is no loosening.
- No finding here.

**Findings**

1. MEDIUM, design, internal/gatecli/scopes_integration_test.go:624-626 (code at internal/gatecli/only.go:151-163). Most of the target-spelling rules `targetNamesDir` adds have no row that would fail if they broke. Unpinned: a `/...` target below the module root (only.go:162 `strings.HasPrefix(dir, base+"/")`), a target that is not a relative path (only.go:154), and the guard that keeps `./held` from naming `heldpkg`. Deleting any one of these branches passes every test. The fix is a tier0 table test of the spellings (`./heldpkg/...`, `./held`, `heldpkg`, an import path, `./heldpkg/`), as rows in the integration subtest or as a unit table at tier0.
2. LOW, design, internal/gatecli/scopes_integration_test.go:624-627. Two narrowed-call behaviours have no row. First, a narrowed marked call under `-C` (`--gate upkeep -C nested .`, which should run `TestNestedHeld`). Second, several targets where one names no marked package and the call still runs the rest. Evidence: only.go:113-121 and scope.go:688-693 (`guardScanDir` returns `request.dir`).
3. LOW, design, internal/gatecli/only.go:49. The diff makes a listing failure refuse a marked call with explicit targets, where before it only warned, and no row covers that. The unlistable-module row runs `--gate upkeep` without targets. The fix is a `--gate upkeep ./heldpkg` refusal row beside it.
4. LOW, design, internal/gatecli/tierrun_test.go:360-380 (code at tierrun.go:259-271). No row pins the first reading: `wait` starts at 0, so a first reading above one poll counts as 0. No row has a step of exactly wait+poll either, so the strict `&gt;` is unpinned. Whether counting the first reading as 0 is correct belongs to the correctness lens; for this lens the behaviour has no row.
5. NIT, design, internal/gatecli/tierrun_test.go:361. If the suspend cap broke, `ASuspendBetweenTwoPollsKeepsTheTimeLeftOnTheBound` would hang until the test timeout instead of failing cleanly. The loop reads `tt.wantPolls` from a channel the goroutine stops feeding once it cancels. A select on `ctx.Done()` around the read would make it fail on the spot.

**Tool calls**

1. Read the rest of the `TestWithTimeoutMin` loop and the whole marked-key integration subtest: my context held only the diff hunks of these tests, not their bodies.
2. Searched the test files for other marked-key target rows (with `-C`, `./...` below the root): to confirm no other test covers the spellings in findings 1 and 2.
