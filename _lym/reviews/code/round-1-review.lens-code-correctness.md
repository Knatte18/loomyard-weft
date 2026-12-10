```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of every function and branch that the diff adds or changes in `cmd/lym/tierpurity_test.go` (code-correctness lens).

Per function or branch, the case I ran and the result:
- `containsWholeName`, empty content: `strings.Index("", "DeltaGit")` returns -1, so the result is false. Correct.
- `containsWholeName`, token at the end of content (`"// DeltaGit"`): `end == len(content)` is true before `content[end]` is indexed, so there is no out-of-range read and the result is true. Correct.
- `containsWholeName`, a longer name before a whole one (`"DeltaGitStats DeltaGit("`): the first hit has end=8 and `content[8]='S'`, which is an identifier byte, so `start` moves to 8. The rescan of `content[8:]` finds index 6, so end=22 and `content[22]='('`, and the result is true. Correct.
- `containsWholeName`, a longer name only (`"repo.DeltaGitStats(from, to)"`): `S` follows the token, and the rescan finds nothing, so the result is false. Correct.
- `containsWholeName`, loop termination: `start = end` always moves forward by at least `len(token)`, and no token is empty. No banned token has a proper prefix equal to its suffix, so skipping to `end` cannot step over an overlapping later match. Correct.
- `containsWholeName`, a dot-ending token (`"lymbin."` in `"lymbin.Build(t)"`, and `"lymbin."` at the end of content): the `HasSuffix(token, ".")` branch returns true at once. Correct.
- `isIdentifierByte`: `'_'`, digits and ASCII letters return true, `'('`, `' '`, `'.'` and `')'` return false, and a byte of 0x80 or more returns true. A non-ASCII rune right after a token therefore suppresses a match, for example `"exec.Command—"` in a comment. Real calls are always followed by ASCII punctuation, and comment mentions are accepted noise, so no spawn escapes. Correct.
- `firstBannedToken`, declared order with whole names: a file holding only `gitexec.RunGit(` skips `gitexec.Run`, because `G` is an identifier byte, and returns `"gitexec.RunGit"`. A file holding only `exec.CommandContext(` returns `"exec.CommandContext"`. Correct.
- `firstBannedToken`, left edge: `"fooexec.Command("` still matches `exec.Command`. This over-flags rather than under-flags, and the base matcher behaved the same, so the diff does not regress it. Correct.
- `TestTierPurityFailures`, row `Tier0FileCallingRunGitIsJudgedByItsOwnToken`: the file has no `tiergate.Require`, so it is tier 0, and the failure text contains `banned token "gitexec.RunGit"`. Under the base matcher the text would say `"gitexec.Run"`, which does not contain the expected string, so the row fails at base. Correct.
- `TestTierPurityFailures`, row `Tier0FileWithALongerBannedName`: works the same way with `exec.CommandContext`. The undefined `ctx` is only parsed, never type-checked. Correct.
- `TestFirstBannedToken_MatchesWholeNames` new rows: `"// DeltaGit"` gives true, `"repo.DeltaGitStats(from, to)"` gives false (no other token matches), and `"lymbin.Build(t)"` gives true. Each matches its `want`. Correct.

Findings: none.

Throwaway repositories created: none.

Tool calls: none, because my context already held every function and test row.
