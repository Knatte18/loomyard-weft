```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or fixes, I looked for the test that would fail if it broke, and checked the diff's tests for redundancy and loosened checks.

**Critical behaviour → test that pins it**

1. Editing a compiled file of `cmd/lym` or its dependencies makes the build run again, so no stale binary is handed back. Pinned by `TestPrebuildLymKeyedBySource/EditedSourceBuildsAgain` (`internal/gaterun/prebuild_integration_test.go:751`).
2. Editing an embedded file makes the build run again. Pinned by `TestPrebuildLymKeyedBySource/EditedEmbeddedFileBuildsAgain` (`prebuild_integration_test.go:752`).
3. A different VCS stamp makes the build run again, so a binary never carries another commit's stamp. Pinned by `TestPrebuildLymKeyedBySource/OtherStampBuildsAgain` (`:753`).
4. An empty stamp always builds. Pinned by `TestPrebuildLymKeyedBySource/UnknownStampBuildsAgain` (`:754`).
5. A key that cannot be read falls back to a build. Pinned through `go env` failing, in `TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild` (`internal/gatecli/test_integration_test.go:1478-1436`): the stand-in prints no `go env` and the test still asserts one build. A failing `go list` takes the same `err` branch in `LymBuild.sourceKey`, so no separate test is needed.
6. Fix 42edb1749: `GOGCCFLAGS` made the key differ on every call. Pinned by `TestPrebuildLymKeyedBySource/UnchangedSourceReusesTheBuild` (`:749`). It runs real `go env` twice over fresh temp directories and asserts no second build, so it would fail if `GOGCCFLAGS` were hashed again.
7. An index entry naming a path outside the store, or a pruned binary, is never returned. Pinned by `TestStorePrebuilt/StoredBySource` rows `IndexNamesNoBinaryEntry` and `IndexNamesAPrunedBinary` (`internal/gaterun/prebuild_test.go:828-829`).
8. A detached runner uses the front's dirty paths only while HEAD's tree matches them. If this broke, a pass could be recorded for a dirty tree. Pinned by the new subtest of `TestGreenRunRecordPass` (`internal/gatecli/green_integration_test.go:62-71`), which covers both the match and the mismatch.
9. A pass is not recorded when HEAD's tree moved during the run. Pinned by the existing `TestGreenRunRecordPass` row "a tree that changed during the run records nothing" (`green_integration_test.go:85`). Its call to `recordPass` now goes through `stillOnTree`.
10. That the detached runner passes `tree.json` to the call is wiring for the single `git status` read, not a critical behaviour. Its effect is only cost, and a broken wiring falls back to `git status`. No test, and no finding.
11. A change of a dependency module (its `go.mod` or version) or of `go env` (for example `GOFLAGS`) should rebuild. No test, but it uses the same hash path as behaviour 1, so it is a single case and no finding.

**Narrow tests and economy**

- The new `TestPrebuildLymKeyedBySource` is one table test.
- `StoredBySource` is a subtest of the existing `TestStorePrebuilt`. Its pruned-binary and traversal rows can't be reached through the public-surface test, and its row `IndexNamesAStoredBinary` adds the last-use refresh assertion. Not redundant.
- The new `readStartTree` subtest is a subtest of the existing `TestGreenRunRecordPass`.
- No narrow test could fold into a broader one, and none is tautological: the expected values are literals or the first build's path.

**Findings**

- **LOW**, consistency, `internal/gatecli/test_integration_test.go:1478-1480`.
  - **Summary:** the build assertion of `TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild` is loosened. It now drops every recorded `go list` run as well as `go env`, but the test's own comment says the key fails at `go env`, so `go list` never runs. If a later change ran a stray `go list` before the build, the test would no longer catch it.
  - **Missing trailer:** no commit in the range carries a `Loosened-Check:` trailer (commit 6d17372de gives the reason only in prose).
  - **Fix:** filter only `record.Args[0] == "env"`, or add the trailer naming the measured cause.
  - **Evidence:** the diff hunk at `test_integration_test.go:1478-1481`, and `lymSourceKey` returning on the `go env` decode failure before `go list` (`internal/gaterun/sourcekey.go:949-956`).

Tool calls:
1. Grepped `internal/gatecli/green_integration_test.go` and the gatecli tests for dirty-worktree and `openGreen`/`readStartTree`/`stillOnTree` coverage. My context held only the diff hunks of that test file, not its existing rows.

I created no throwaway repositories.
