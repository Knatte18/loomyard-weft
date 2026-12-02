verdict: fixed

## Parent changes

## Fixes

- 1503e2e88 — `TestTierPurity_UntaggedTestsSpawnNothing`: removed the stale `allowedSpawners` entry for `cmd/lym/gitrepoboundary_test.go`, whose rewritten doc comment no longer names `gitexec.RunGit`.
- d2dbcb3a7 — `TestHubCatchUp/A_tracking_ref_whose_object_is_empty_returns_ErrFetchFailedLocally_naming_the_ref`: `unreadableTips` had moved to `ForEachRef`, whose `%(objecttype)` and `%(*objecttype)` fields make git open each tip's object, so an empty object file failed the whole listing before any ref was named. Added the gitrepo read `RefTips`, which lists ref names and object names only, as the pre-task `for-each-ref --format=%(objectname) %(refname)` did. `unreadableTips` now calls it, it joins `gitrepoPinnedRunBoundMethods`, and the gitrepo integration test asserts its listing. Tiers 0–2 over `cmd/lym`, `internal/battencli` and `internal/gitrepo` pass: 2122 tests, 0 failed.
