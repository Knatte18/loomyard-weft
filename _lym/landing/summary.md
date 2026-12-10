# Match the tier-0 purity guard's banned tokens as whole names

The tier-0 purity guard in `cmd/lym/tierpurity_test.go` matched each banned token as a raw substring,
so `gitexec.Run` also matched `gitexec.RunGit`, and `exec.Command` also matched `exec.CommandContext`.
A file was flagged under a token that named a different function than the one it called.
Now `firstBannedToken` matches a token only as a whole name: a match counts when no identifier character follows it.

Closes #428

## What changes

- `containsWholeName` replaces `strings.Contains` in `firstBannedToken`.
  A token ending in a dot, such as a package qualifier, still bans every name of its package.
- `bannedTokens` lists each spawning name on its own:
  `gitexec.Run`, `gitexec.RunGit`, `gitexec.RunStdin`, `gitexec.RunWithin`, `gitexec.RunWithEnv`, `exec.Command` and `exec.CommandContext`.
- `TestTierPurity_UntaggedTestsSpawnNothing` now also parses `internal/gitexec`, its in-package test files included,
  and fails when an exported package-level function or variable named `Run*` has no `gitexec.<name>` token in `bannedTokens`.
- `pattern/PATTERN-test-speed.md` states that banned names are matched whole.
- New rows in `TestTierPurityFailures` and in `TestFirstBannedToken_MatchesWholeNames` (renamed from `TestFirstBannedToken_RecognizesDeltaGit`)
  cover a longer name the token prefixes, a token at the end of the source, and a package-qualifier token.

## Design decisions

- `gitexec.RunGit` starts git, so it stays banned in a tier-0 file under a token of its own.
  A tier-0 test that calls `RunGit` still belongs in tier 1; the fix is that the guard now reports the name the file uses.
  A file that mentions only a longer name the tokens prefix, such as `repo.DeltaGitStats`, now passes.
- The raw-substring ban covered every `gitexec.Run*` function by construction; whole-name matching needs an explicit list.
  The export scan in the guard keeps that list from falling behind `internal/gitexec`.
- Only the right edge of a match is checked; the left edge stays unchecked, as before, so `fooexec.Command` still matches `exec.Command`.
  This errs towards flagging too much.
- The matcher and its tests stay in the `_test.go` file beside the guard, since the guard is test-only code.

## Check by hand

- Delete one `gitexec.Run*` entry from `bannedTokens` and run `TestTierPurity_UntaggedTestsSpawnNothing` at tier 0.
  It should fail naming the missing token; restore the entry afterwards.

## Merge danger

**Door:** two-way
**Blast radius:** tests
