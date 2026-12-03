```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of this round's F1 and F2 changes.

Findings left unchecked: none.

no findings

- **F1:** the search over tracked files outside `_lym`, plus `_lym/landing`, found no remaining `unrecordedIssues`, no hand-written `hubissues.IssueRead{...}` slice in a test, and no stale "listing filter" or "an import or a fold" claim. The one `hubissues.IssueRead{Issue: issue}` hit, `internal/boardcli/intake.go:315`, is production code. The remaining "board filter" mention in `mail-board.md:133` describes what should replace the `List` closure and no longer claims the filter is driven. The parent's diff of `dobbyintake.go` against the merge base printed nothing.
- **F2:** neither the `mail-board.md` rows nor `_lym/landing/summary.md` still says an exported tick entry is needed.

Tool calls:
- `git grep` and `grep` for F1's symbols and claims with `':!_lym'`: my context lacked a repo-wide search, and the call failed on the pathspec syntax.
- `git grep` and `grep` for F2's tick-entry claim with the same pathspec: also failed.
- `git grep` and `grep` for both sets with `':(exclude)_lym'`: the working rerun of the two searches above.

I created no throwaway repositories.
