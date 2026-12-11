```yaml
lens: fix-proposal
outcome: reported
```

The fix-proposal check found nothing. I checked three proposals the fixer carried out as written, and none of them is wrong.

- **F2 (doc lines on MergeTasks and UpsertTasksBatch):** both now say the report carries the render warning. That is true: both methods go through `writeReporting`, which sets `report.RenderWarning`.
- **F1, CLI part (`set-status`, `remove`, `rename` and `prune` print the warning under the envelope's `warning` key):**
  - The envelopes are otherwise unchanged. `set-status` still puts the released members in `notice`.
  - A dry-run prune returns `noWrite`, so it carries no warning.
  - On a rename that saves but fails to move its decision record, the `warning` sits in the error envelope beside the fields that were already there.
  - Nothing outside `internal/board*` calls `SetStatusReleasingProject` or the removed `outputSuccessWithNotice`, so the signature change and the deletion break no caller.
- **F1, web server part (release, draft and undraft add the warning to their answer):** the viewer page stores `answer.warning` for any write that lands, whatever its op, and shows it on the entry (`internal/boardengine/board.html:862-865`). So the release, draft and undraft warning reaches the page, and the widened `boardserve/doc.go` line matches what the page does.

I created no throwaway repository. Tool calls:
1. Grepped the repo for callers of `SetStatusReleasingProject`, `outputSuccessWithNotice` and `RemoveTaskReporting` outside `internal/board*`. My context only held the internal grep.
2. Grepped `internal/boardserve` for the viewer page's handling of `warning` and listed the directory. The page source was not in my context, and the page is not in that package.
3. Located the files that use the write route and grepped them for `warning`, which found the page at `internal/boardengine/board.html`.
4. Read `board.html:845-875` to see whether the page shows a warning for every op or only some.
