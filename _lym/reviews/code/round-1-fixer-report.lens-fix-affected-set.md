```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of whether the fixes cover every member of each finding's set.

**Findings left unchecked:** none. I reran the searches for F1/F2 (one combined search), F3, F4 (two searches) and F7. F5 and F6 name single sites, not sets.

**Findings**

1. **MEDIUM**: the new warning wording in the `AccountOverview` doc (`accountverbs.go:270`), `claudeengine/doc.go:176`, `docs/overview.md:526` and `docs/reference/claude-accounts.md:202` claims more than the code does.
   - All four say it warns when no registered account is the hub's, or is one the hub's letters map to.
   - The code warns only when `letters.listed != nil && len(overview.Accounts) == 0`.
   - With `claude.account_letters` empty, a machine can register accounts that no letter maps to, for example only number 30 with no `account_numbers` entry. `hubCandidates` is then empty and `NextReason` says no registered account is one the hub's letters map to, but no warning is set.
   - This rests on reading `hubLetters` and the `AccountOverview` branch; I did not run that case.

2. **LOW**: `internal/beamcli/cli.go:354-355` is a missed member of the F1/F2 set.
   - The `lym beam status` help still says "The accounts section holds the lines a beam's window draws for this machine's Claude accounts".
   - That block now holds only the hub's accounts while `claude.account_letters` is set.
   - The fix updated the twin help text in `internal/battencli/overview.go:688-689` but not this one.

I found no missed member for F3. For F7, `accountkeeper_test.go:47` and `accountrow_test.go:233` still do the same inline `account_letters` replacement. The finding named only `lettersEngine` and the fix did not make them worse, so I do not count them as a finding.

**Tool calls**
- `git grep` for view descriptions of registered or machine accounts: my context held only a narrower search from before the edits (F1/F2).
- `git grep` for sites listing the overview's warnings: needed to see every twin of the changed warning sentence (F4).
- `git grep` for login and next-pick reason text and `NextReason` consumers: the consumers of the changed reason were not in context (F4).
- `git grep` for `account show` descriptions, plus the `ShowAccounts` paragraph of `claudeengine/doc.go`: that paragraph and the CLI sites were not all in context (F3).
- `git grep` for `account_letters: []` in Go files: other inline writes were not in context (F7).
- `git grep` with surrounding lines in `internal/beamcli/cli.go`: that help text had appeared only as one matched line.

I created no throwaway repositories.
