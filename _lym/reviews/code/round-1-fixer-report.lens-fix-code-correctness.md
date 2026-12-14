```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checking the correctness of the fix's changed code.

Two findings, both LOW. I found nothing at BLOCKING or MEDIUM, and no broken caller of a changed signature.

1. **LOW**: `dotgit.ParseHead` as used by `HostHeadOnOwn` (`internal/dotgit/dotgit.go`, `internal/fabricengine/hostreset.go`). The HEAD check now accepts a symbolic ref outside `refs/heads/` whose text equals the branch name.
   - With HEAD holding `ref: me/pt` and own branch `me/pt`, `ParseHead` cuts `ref:`, `TrimPrefix(..., "refs/heads/")` does nothing, and it returns `me/pt`. `HostResetHeadRefusal` then returns "".
   - The old exact comparison with `ref: refs/heads/me/pt` refused this.
   - The doc says any non-branch ref answers its full name, so that name can collide with a short branch name.
   - git should not accept such a HEAD, which I did not verify. If so, the reset would push and move the branch before the confined `read-tree` fails. Only the confined session can write that HEAD.
2. **LOW**: `unfinishedReset` (`internal/fabricengine/hostgit.go`) and the `ErrRefMoved` wrap in `HostResetOwnBranch`. The undo-failed message is wrong in the main case where the undo fails.
   - The undo is a compare-and-swap from `target`, so it fails with `ErrRefMoved` when the branch no longer holds `target`. The message still says "the branch stayed at <target> and could not be moved back".
   - With `originTip == ""`, `errors.Is(err, gitrepo.ErrRefMoved)` also matches this wrapped error. A second way forward (`lym webster reset --to report-head`) is then appended after the `git read-tree` one.

On the tests: I ran nothing. By reading, the `index.lock exists` assertion would also fail with only the pre-check removed, because git's own error reads `index.lock': File exists`.

Tool calls (2):
- `grep` over `internal/websterengine/reset.go`, `internal/gitrepo` and `internal/runplan/report.go`, to see whether the reset target is always a full object name (the undo needs one). My context lacked `PlanReset`.
- Read `resolveReportHead` and `validSHA` for the same question. Abbreviated report heads of normal length are expanded to full names, so this is not a finding.

I created no throwaway repositories.
