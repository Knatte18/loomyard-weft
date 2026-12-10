---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: cmd/lym/tierpurity_test.go#TestTierPurity_UntaggedTestsSpawnNothing
    summary: Whole-name matching swaps the prefix ban that covered every gitexec.Run* function by construction for a hand-kept list, and nothing checks that list against internal/gitexec's exports, so a new gitexec.Run* export would pass the tier-0 guard without a warning
    fix: "In TestTierPurity_UntaggedTestsSpawnNothing (cmd/lym/tierpurity_test.go, package main), after the walk, parse every non-_test .go file in filepath.Join(scankit.Root(t), \"internal\", \"gitexec\") with go/parser (go/parser, go/token and strings are already imported, and path/filepath needs adding). Collect each top-level *ast.FuncDecl with no receiver whose name is exported and starts with \"Run\". For each name for which \"gitexec.\"+name is missing from bannedTokens, call t.Errorf naming the missing token and telling the reader to add it to bannedTokens. Fold the check into the existing guard rather than adding a top-level test. That keeps it under the guard's //lym:only parent-align finalize marker, and the test budget gains no test. Today's exports (Run, RunGit, RunStdin, RunWithin, RunWithEnv in internal/gitexec/gitexec.go:447-497) all have tokens, so the check passes now. Unverified: that the check fails once a token is removed from bannedTokens, which the fixer confirms by deleting one entry locally and putting it back."
---

### [MEDIUM] The gitexec run-function tokens are a hand-kept list that nothing pins

**Location:** `cmd/lym/tierpurity_test.go:75-88` (`bannedTokens`), with the check to go in `TestTierPurity_UntaggedTestsSpawnNothing`.

**Issue:** At the merge base, the raw-substring token `gitexec.Run` banned every `gitexec.Run*` function by construction.
Under whole-name matching, the diff lists today's five run functions one by one.
That matches the package's current exports (`internal/gitexec/gitexec.go:447-497`), so no file's verdict changes today.
The rule in `pattern/PATTERN-test-speed.md` bans every "`gitexec` run function", though, and the guard now enforces only the listed names.
A run function added to `gitexec` later would slip past the tier-0 guard with no warning, and nothing in the repository would notice the list had fallen behind.
The issue asked for this narrowing for `gitexec.Run` itself, but not for the loss of family coverage.
The diff carries no `Loosened-Check:` trailer for it.

## Focus verdicts

- **RunGit "judged on its own".** Not a defect.
  `gitexec.RunGit` starts git (`internal/gitexec/gitexec.go:447`).
  The base text of `PATTERN-test-speed` already bars `RunGit` by name in a file of `tier0` tests, and a constraint outranks the fasit.
  Under its own token, `RunGit` is judged on its own name.
  The change description says plainly, under Design decisions, that a tier-0 test reaching `RunGit` still moves to tier 1.
  The issue's motivating case stays flagged, and the repository's own rule requires that.
- **Explicit enumeration as a loosened check.** Raised as F1.
- **Scan loop correctness and left-edge asymmetry.** The scan is correct at every boundary tried: empty content, a match at the end, a longer name before a whole one, and a trailing-dot token.
  Only the right edge is checked, so `fooexec.Command` still matches `exec.Command`.
  The base matcher behaved the same way, the asymmetry errs towards flagging too much, and `containsWholeName`'s doc states exactly "no identifier character right after it".
  No defect.
- **DeltaGit and hubforge narrowing.** Intended, and covered by the `bannedTokens` doc ("A token ending in a name matches that whole name only") and the PATTERN line ("Each banned name is matched whole").
  A repo-wide grep finds no longer name for any `hubforge` token, and `DeltaGitStats` appears only in the new test row, so no verdict changes.
- **Wording against the implementation.** The file head, the `bannedTokens` doc and the PATTERN bullet agree with the code.
  My directive declares no PATTERN changes, so there is no declared entry to check landed.
- **Tests.** Each new row tests what its name says, and both new `TestTierPurityFailures` rows fail under the base matcher, which reported the shorter token.
  The `testtiming:keep` note still holds.
  The rows sit in the two existing table tests, and none duplicates another.

## Rejected

- Dropping the motivating `RunGit` case from the ban: rejected because `PATTERN-test-speed` bars `RunGit` in `tier0` files and `RunGit` spawns git.
- A non-ASCII byte right after a token suppresses a match: only a comment or string mention can be followed that way, since a real call is followed by ASCII punctuation, so no spawn escapes.
- The old test name lingers in generated benchmark and research data files: those are dated measurement records, which the prose exception covers.
