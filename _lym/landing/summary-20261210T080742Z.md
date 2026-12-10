# Match the tier-0 purity guard's banned tokens as whole names

The tier-0 purity guard in `cmd/lym/tierpurity_test.go` matched each banned spawn token as a raw substring.
So `gitexec.Run` also caught `gitexec.RunGit`, `RunStdin`, `RunWithin` and `RunWithEnv`,
and `exec.Command` also caught `exec.CommandContext`.
Each match then reported the shorter token, never the name the file uses.

## What changes

- `firstBannedToken` matches a token ending in a name only where no identifier character follows it,
  so a longer name that the token only prefixes no longer matches.
  A token ending in a dot, such as `lymbin.`, still bans every name of its package.
- Every spawning name is now a token of its own:
  `gitexec.Run`, `gitexec.RunGit`, `gitexec.RunStdin`, `gitexec.RunWithin`, `gitexec.RunWithEnv`, `exec.Command` and `exec.CommandContext`.
  Each one is reported by its own name.
- `pattern/PATTERN-test-speed.md` states that each banned name is matched whole.

## Design decisions

- `gitexec.RunGit` stays banned in tier-0 files, now under its own token.
  The background of `PATTERN-test-speed` bars `RunGit` by name in a file of tier-0 tests, and every `gitexec` run function can start git.
  So a tier-0 test that reaches `RunGit` still moves to tier 1,
  even one that drives `RunGit` to a refusal before git runs, such as a remote host wait past its limit.
  Whole-name matching only stops a token from catching a longer name that it prefixes.
  No current `gitexec` or `exec` name was spawn-free, so no file's verdict changes, only the token that its failure names.
- The guard stays textual rather than reading the AST, so a comment or string mention of a banned name still trips it, as before.

## Tests

- `TestTierPurityFailures` gains rows for a tier-0 file calling `exec.CommandContext` and one calling `gitexec.RunGit`.
  Each row expects the failure to name the longer token, which the old matcher reported as the shorter one.
- The guard and its matcher live in the same test file as these tests, so no test can run the old matcher beside the new tests.
  Moving the matcher into a production file would put a function only tests call there.
- `TestFirstBannedToken_RecognizesDeltaGit` becomes `TestFirstBannedToken_MatchesWholeNames`.
  It gains rows for a token at the end of the source, a longer name the token prefixes, which now passes,
  and a package-qualifier token, which still matches any name after it.

## Merge danger

**Door:** two-way
**Blast radius:** tests
