```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fixer carried out (F18–F23).

1. **LOW**: `_lym/plan/08-fabricengine-host-merge-steps.md`, "**The parent tip**" (from F18's "name the parent ref ... and use the same one for `HostMergeRecordRefusal`'s `ParentTip`"). Re-picking one tip at `continue` can refuse a legitimate conflicted merge.
   - **Case:** local `<parent>` is behind `origin/<parent>` at `merge-in`, so the pick records the origin tip as `warp_source`. Before `merge --continue`, local `<parent>` gets a commit that origin lacks.
   - **Result:** local is no longer an ancestor of origin, so `pickMergeSource` answers the local tip. `warp_source` is not an ancestor of it, and `HostMergeRecordRefusal` calls the source foreign.
   - **Cost:** the refusal's way forward is `git reset --hard <own tip>`, which discards the resolutions.
   - **Change:** have `SourceOnParent` accept a source that is on either of the two refs.

No findings on the other carried proposals. These are the cases I tried:
- **F18, empty `RecordsSource`:** `merge.go` documents an empty `WeftSource` as a supported state.
- **F19, store-handle reads:** go-git opens a bare directory, so `RefSHA` works on the common-dir handle.
- **F20, sending by name:** `ActionPush` carries `Ref: facts.Branch` and `runPush` hands it to `pushCheckout`, so the named branch reaches `PushBranch`.
- **F23, run-directory assertion:** my grep found nothing that removes broker run directories.
- **F21 and F22:** I built no breaking case.

Tool calls (no throwaway repositories created):
- grep of `pushCheckout` callers and `runPush`: my context lacked the `ActionPush` runner.
- grep of `WeftSource`/`RecordsSource` and `goGit`: my context lacked the uses of an empty records source and how the go-git handle opens.
- `internal/fabriccore/merge.go` slice and grep of `mergeflow.go`: my context lacked the records-side judgments.
- grep of `ActionPush` in `fabriccore`: my context lacked whether the push rule sets `Ref`.
- grep for broker run-directory removal: my context lacked whether run directories persist.
