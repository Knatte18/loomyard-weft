```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

What I checked:
- **`landNoticeLine`:** I traced one empty landing with slug `task` and `ChangeDescription` set to `_lym/landing/summary.md`. It produces the expected line ending in `lym report landed --slug task --extract <dir> restores it`. With an empty `ChangeDescription` it falls back to the plain empty-landing line, and the `!Landed` and `LandingCommit == ""` paths are unchanged.
- **The `dobbyRunViews` closure in `battencli`:** when `ReadLandedCommit` fails, it returns before setting `EmptyLanding` or `ChangeDescription`, so no line names the description by mistake. On success with `EmptyDiff` true, the path is `_lym/landing/summary.md`, since `LandingDirRel` joins `lymdirs.LymDirName` and `landingDirName`. That matches the test fixture's literal.
- **The revert:** `git diff main` over `internal/landingshed`, `internal/shedrun` and `internal/lymdirs` is empty. `recordLanding` is back to the main version and no copy path remains.
- **Callers:** no reference to `KeptDescription`, `KeepDescription` or `KeptDescriptionRel` is left in `internal`. `ChangeDescription` is set only in `battencli/dobbyreads.go` and read only in `landnotice.go`.
- **Red-check:** the fixer's run showed the two changed `TestLandNotices` rows fail when the suffix branch is broken.

Tool calls:
1. I read `internal/loomengine/config.go` for `LandingDirRel`'s value, ran `git diff main` on the reverted packages, and grepped for stale names. My context held neither that function's body nor a diff of the revert against main.

No throwaway repository was created.
