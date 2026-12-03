```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set against its surroundings.

1. **MEDIUM**: `_lym/landing/summary.md`, "A pending-teardown record keeps the follow-up job's tagged tip in `then_weft_tip`, and its way forward pushes that tag too."
   - This holds only for a record with no recorded way forward: `internal/fabricengine/pendingteardown.go` composes the pushes only under `if record.WayForward == ""`.
   - When the main job's archive fails, the follow-up is not run (`internal/fabricengine/remoteteardown.go:73`, `job.Then != nil && out.err == nil`).
   - `teardownFailures` (around `remoteteardown.go:375-389`) then builds a push for `job.WeftTip` alone and adds `Then` failures only when `out.then != nil`. `keepFailedTeardown` records that way forward.
   - The listed record therefore still names only the main tag's push, although the follow-up's tip was tagged locally.
   - Either narrow the sentence to a record with no recorded way forward, or carry the follow-up's push into the recorded one.

2. **LOW**: `internal/fabricengine/pendingteardown.go`, the new loop over `record.WeftTip` and `record.ThenWeftTip`.
   - `ownTaggedTip()` returns `OwnRecordsTip` even when it equals the main `taggedTip()`; `separateOwnTip` only suppresses the second tag.
   - The row `AnOwnRecordsTipTheArchiveTookIsNotTaggedTwice` builds exactly that state: `checkedOutJob(after)` gives `job.WeftTip == job.Then.WeftTip`.
   - The listed way forward then reads "push the archive tag with X, then push the archive tag with X, then run ...", so equal tips should give one push.

3. **LOW**: `internal/fabriclayout/verbresults.go` `OwnSiblingBranchKeptReason`, with its twin `OwnBranchKeptReason`.
   - `internal/pairteardown/originseams.go:192` copies only `result.Removal.CodeBranchKeptReason` into `TeardownReport.Kept`.
   - A kept own code or own records branch is therefore missing from that report. The fix added the new reason to the `lym fabric remove` envelope but not to this other consumer of the kept reasons. The gap for `OwnBranchKeptReason` predates this fix round.

I found no stale sibling text in `runpusher/doc.go`, the `Remove` doc comment, the help text or `fabriccli/doc.go`.

Tool calls:
1. Grep of the package `doc.go` files and of consumers of `CodeBranchKeptReason` and `WeftTip`: my context had no search of these siblings.
2. Read of the `remove.go` doc comment and result assembly, `originseams.go` and `remoteteardown.go`: my context had not shown these spans.

No throwaway repositories created.
