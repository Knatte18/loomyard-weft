```yaml
lens: code-tests
outcome: reported
```

Task: own the code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it.

**Per behaviour, the test that pins it**
- **A token no longer matches a longer name it prefixes** (the defect the Root-Cause trailer names): pinned. `TestFirstBannedToken_MatchesWholeNames` row "longer name the token prefixes" (`DeltaGitStats` → false) fails under the old `strings.Contains`. `TestTierPurityFailures` rows `Tier0FileWithALongerBannedName` and `Tier0FileCallingRunGitIsJudgedByItsOwnToken` also fail under the old matcher, which reported `"exec.Command"` / `"gitexec.Run"`. Evidence: `cmd/lym/tierpurity_test.go:183-184,226`.
- **`exec.CommandContext` is still banned now that `exec.Command` no longer catches it** (90 uses repo-wide, so dropping this token would let the guard pass every one of them): pinned by `Tier0FileWithALongerBannedName` (`cmd/lym/tierpurity_test.go:183`).
- **`gitexec.RunGit` is still banned under its own token:** pinned by `Tier0FileCallingRunGitIsJudgedByItsOwnToken` (`cmd/lym/tierpurity_test.go:184`).
- **`gitexec.RunStdin`, `RunWithin` and `RunWithEnv` are still banned:** no row. Each is a single key, and the rubric says a missing test for a single key is no finding.
- **A trailing-dot token (`lymbin.`) bans every name of its package:** pinned by "package qualifier token bans every name" (`cmd/lym/tierpurity_test.go:227`). Without the `HasSuffix` branch, `B` after the dot reads as an identifier byte and the row fails.
- **A match at the very end of the content:** pinned by "token at the end of the source" (`cmd/lym/tierpurity_test.go:225`). Without the `end == len(content)` check, `content[end]` panics.
- **The scan restarts after a longer-name hit and still finds a later whole name** (e.g. `DeltaGitStats … DeltaGit(`): no row. If this broke, the guard would let a tier-0 spawn through. That costs test speed but lands no wrong code, loses no data and corrupts no record, so it is not critical and no finding.

**Findings**

None. All new rows sit in the two existing table-driven tests, so there are no narrow standalone tests to merge. Each of the two `TestTierPurityFailures` rows pins a separate token entry, so neither is redundant. The `TestFirstBannedToken_MatchesWholeNames` rows cover cases `TestTierPurityFailures` does not: a negative prefix, end of content, and the qualifier token. The `testtiming:keep` note still describes what the renamed test does.

I made no tool calls and created no throwaway repositories.
