```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function, branch and error path the diff adds or changes, run one concrete case and say whether the result is correct.

**Functions and branches, the case run, and the result**

- **`renderEarlierCommits`, nil line:** no items, renders `"none"`. Correct.
- **`renderEarlierCommits`, only `RecordsOnly` commits:** all skipped, renders `"none"`. Correct.
- **`renderEarlierCommits`, SHA shorter than 12 characters (e.g. `"abc"`) or empty:** `min(shortSHALength, len)` stops the slice going out of bounds. Correct.
- **`renderEarlierCommits`, empty message:** `Cut` gives subject `""` and the item is ``- `sha` `` with a trailing space. Harmless.
- **`renderEarlierCommits`, message `"subj\n\nbody"`:** subject is `"subj"`, and line order is kept. Correct.
- **`earlierCommitList`, `ReadOrigin` returns an error:** logs, then returns `unreadEarlierCommits`, so the fixer still starts. Correct. In practice this is unreachable: `originSlug` (run.go:590) already returned `""` on the same error, so `handsOff` turns the request down before `earlierCommitList` runs.
- **`earlierCommitList`, `ReadOrigin` finds no record (`found` is ignored, `ParentBranch` is `""`):** `BeamLineCommits` refuses, and the fallback text renders. Also unreachable for the same reason, since `originSlug` returns `""` when `!found`. Correct.
- **`earlierCommitList`, a git step inside `BeamLineCommits` fails (`ResolveSHA` of a parent branch with no local ref, `MergeBase`, `Log`, `CommitDetail`):** the error propagates, is logged, and the fallback renders. Correct, and no state is left behind because the function is read-only.
- **`earlierCommitList`, no commits beyond the merge base:** `CommitsNotIn` returns empty, giving `nil, nil`, which renders `"none"`. Correct.
- **`earlierCommitList`, ordering:** `BeamLineCommits` reads `Log` newest first, stops at the first commit that is not the branch's own, then runs `slices.Reverse` (beamline.go:89). The list is oldest first, as the card body states. A Parent-Align merge on the first-parent line is listed under its merge subject, which is correct.
- **`cardFixerSpec`:** `earlier_commits` is always non-empty: a list, `"none"`, or the unread text. So `FillOptional` (prompt.go:103) never rejects it. If a hub's seeded body was hand-edited and lacks the marker, the extra value is ignored rather than refused. Correct.
- **`newCardFixer`, kit returned on a green verdict:** `earlierCommitList` runs inside `newCardFixer`, and `runWithFixer` calls `seams.cardFixer` before the gate runs (detachfixer.go:112). So the git reads run on every card gate `test` call that has a fixer configured, including calls that pass. The result is correct; the cost is the finding below.
- **Include resolution:** `ReadForEngine` resolves plain includes (`plainIncludes=true`, engineblock.go:88) and strips the fragment's leading comment. The fragment declares no marker, so it adds nothing for `FillOptional` to check. Correct.

**Findings**

1. **LOW, design. `internal/gatecli/cardfixer.go`, `newCardFixer` → `earlierCommitList`:** the commit list is read on every card gate `test` call with a fixer configured, before the gate runs, including calls that pass and never reach a fixer. One read costs `ReadOrigin`, then `rev-parse`, `merge-base`, `rev-list` and `log`, then one `CommitDetail` git spawn per commit on the branch. That cost scales with branch length on the common green path. Evidence: detachfixer.go:112, where `seams.cardFixer(request)` is called before `d.runRequest`; detachfixer.go:119, where the kit is used only after a red verdict; cardfixer.go `earlierCommitList`, called from the kit literal; beamline.go:74, a `CommitDetail` call per commit. Fix: build the list in `fixAndRerun` or `cardFixerSpec`, which run only on a red verdict, and keep the warn-and-fallback path.

I created no throwaway repositories.

Tool calls:
1. `grep` of `originSlug` and of the `cardFixer` seam call sites in `internal/gatecli`: my context did not show whether a missing origin record could reach `earlierCommitList`, or when the kit is built.
2. `sed` of detachfixer.go lines 85–150: my context did not show whether the kit is built before or after the verdict.
