```yaml
lens: fix-proposal
outcome: reported
```

Task: challenging the reviewer proposals the fixer carried out (fix-proposal lens).

Challenged: F1, F2, F3, F4, F5, F6, F7, F9, F10, F12, F13. I built no breaking case for F1–F7, F9 or F10.

**Findings**

1. **LOW**: `PendingTeardownOf` sets `ThenWeftTip`, and `pendingteardown.go` appends a push for it (F12).
   - **Summary:** when the slug's own records tip equals the pair's records tip, the listed way forward names the same hand push twice.
   - **Evidence:** `RemovalJob` sets `Then.WeftTip: facts.ownTaggedTip()` even when it equals `facts.taggedTip()`. The `TestRemoval` row `AnOwnRecordsTipTheArchiveTookIsNotTaggedTwice` builds that state (`checkedOutJob(after)`, with both tips `after`). `PendingTeardownOf` copies both tips, and the loop over `{record.WeftTip, record.ThenWeftTip}` appends two identical `ArchiveTagPush` values, so the text reads "push X, then push X, then run …". The second push changes nothing, so the cost is a confusing message. Skipping `ThenWeftTip` when it equals `WeftTip`, in either place, closes it.

2. **LOW**: the new removal sentence in the `fabriccli/doc.go` Remove section and in the `remove` help text, "while the branch it stood on/the pair stood on is deleted locally alone" (F13).
   - **Summary:** this holds for the code branch only. With `--remote`, the records branch of the branch the pair stood on is still deleted on origin.
   - **Evidence:** `RemovalJob` sets the main job's `WeftBranch` to the checked-out branch's records branch, with `DeleteWeftOnOrigin: facts.Remote && !facts.SiblingBranchLeft`. `checkedOutJob` in `removal_test.go` expects `WeftBranch: colleagueWeft` with `DeleteWeftOnOrigin: true`. A reader could conclude the colleague's records branch survives on origin. Saying "the code branch it stood on" and noting that its records branch goes as before would fix it.

**Extra tool calls**
- Grep for `ActionTag`, `RemovalFailure` and `RemovalResult` consumers, plus `archiveTagPushOf`: my context lacked the engine's use of tag outcomes and the push builder.
- Read `remove.go` around `RemovalFailure` and `runTag`: my context lacked how a failed tag is reported now that the own tag runs first. Nothing breaks there.

I created no throwaway repositories.
