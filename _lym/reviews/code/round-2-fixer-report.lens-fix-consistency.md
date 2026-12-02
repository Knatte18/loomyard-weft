```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change set (PATTERN.md bullet, `ghguard_test.go` allowlist reason, `beamcli/cli.go` `Long` trim) for sibling or twin text left out of step.

- LOW: `cmd/lym/ghguard_test.go:154`. The import-failure message still says "only PR-Review, Finalize and pair teardown, with the wiring that serves them, may open, merge or close a pull request". The amended bullet and the allowlist reason now name `lym beam ready` under review, and the old message already left out `lym beam pr`. The message is a twin of the clause, so it is stale. It only prints on a violation and `beamcli` is allowlisted, so behavior is unaffected.
- LOW: `cmd/lym/ghguard_test.go:123`, the `TestPullRequestGuard_OnlyLandingAndTeardown` name and doc. The name says "OnlyLandingAndTeardown" and still omits `beam pr` and `beam ready`. This was already stale before the fix. It is an identifier, so a rename is optional.
- Everything else agrees with the change. The `PATTERN.md:29` wording matches the review's proposed text. The other mentions of the old verb list are in `docs/research/` and a replayed prompt, which are dated snapshots and out of scope. No other production file or doc restates the verb list.
- The `Long` trims in `cli.go` lose two statements: "`lym beam land` refuses it" for an unflagged beam, and "A beam already flagged is reported as such". Neither is contradicted elsewhere. `doc.go`'s `# ready` section still carries them, and `Long` is only a help summary under a byte cap.
- The dropped phrase "as a task under review does" has no sibling that depends on it.

Throwaway repositories created: none.

Tool calls:
1. `grep` for "pair teardown" across `.go` and `.md` files, to find twin statements of the verb list that my context lacked.
