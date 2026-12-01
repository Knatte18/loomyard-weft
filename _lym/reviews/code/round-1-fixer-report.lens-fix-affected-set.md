```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches behind the review's set-based findings (F1, F6, F2).

**Unchecked findings:** F2's search over the pinned git-backed local reads was not rerun, because the new "also" wording enumerates no set that could miss a member. F3, F4, F5 and F7 have no set-based premise.

**Findings**

- **LOW:** `_lym/landing/summary.md`, `## What changes`, the `PATTERN-gitrepo-client-boundary.md` bullet. It is a second statement of the rule F2 corrected and was left as it was. It reads "now says when a gitrepo local read runs git: where go-git lacks the mode, or where its walk grows with the history". That presents the two reasons as the whole set, which F2 held false because `IsAncestor`, `CommitsNotIn`, `NewPathsIn`, `ConflictedFiles` and `MergeHeadPresent` run git for other reasons. The pattern bullet now says "also runs git". An "also" or "two more cases" wording would match it.

**Checked, no gap**

- **F1:** `FirstParentPathCommits` and `FirstParentMessagesContaining` both carry `--no-show-signature`. `FirstParentSHAs` uses `rev-list`, which ignores the setting.
- **F6:** `AnchoredFileFirstParentHistory` is also called at `internal/loomcli/wiring.go:924` (state history), besides `internal/weavercli/wiring.go:60` and `projectrecord.go:108`. The other `TrailerCommits` callers are `decision.go:1852`, `driftwiring.go:332` and `trailercommit.go:176`. The summary's "such as" list still holds, and `**Blast radius:**` takes any one word (`internal/summaryparser/description.go:61`), so `fabric` is valid.

**Outside this change set (one note):** other parsed `git log` or `show` calls also lack `--no-show-signature`, for example `internal/fabricengine/index.go:181`, `landing.go:99`, `landingchain.go:168`, `remove.go:937` and `internal/gitrepo/gitrepo.go:381`. The fix neither touched nor reached them, and I did not test whether each parse breaks.

**Tool calls**

1. Grep for `"log"`, `"show"` and `"whatchanged"` call sites: my context only held the `gitrepo` ones.
2. Grep for callers of the switched and new functions: my context did not hold the full caller set.
3. Grep for the blast radius vocabulary: my context did not show what values the line accepts.
