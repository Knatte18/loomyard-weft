```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the fix's changed text agrees with the siblings and cross-references it touches.

Three findings, two MEDIUM and one LOW, plus a note at the end.

1. **MEDIUM: overview contradicts card 3 on `ErrStrayPathKept`.**
   - Changed text: card 3, Action list: "The refill check's `ErrStrayPathKept` ends no list: the engine keeps it as `strayErr` and returns it after the job is handed". The fix also dropped "the refill check keeps `ErrStrayPathKept`" from the runner-error sentence.
   - Summary: the twin in `00-overview.md` was left as it was. Its "action kinds and outcome classes" decision (line 33) still says "When an action list ends on a failed action, the engine returns that runner's own error, so the sentinels callers match (`ErrPairBusy`, `ErrArchiveFailed`, `ErrStrayPathKept`) survive the move".
   - Evidence: on the remove path only the refill check wraps `ErrStrayPathKept` (`internal/fabricengine/remove.go:303`). The other wraps are in `RemoveStrayTaskPath` (`destroy.go:1425`) and `removeIgnoredTaskPath` (`destroy.go:1478`), and no card 2–5 runner calls either one. So no list-ending runner in cards 2–5 returns that sentinel any more, and the shared decision should drop it or name the post-hand-off return.

2. **MEDIUM: the new rereads add reads that cards 2 and 3 say do not happen.**
   - Changed text, card 2, Engine: "the reader fills it into the job's `TeardownSide` on a `Reread` of `FieldTeardownOrigin` that the rule's answer names after each delete".
   - Changed text, card 3, Action list: "an `ActionRefDelete` of the local task branch … the list ending there with a `Reread` of `FieldPair`".
   - Summary: card 2 defines `FieldTeardownOrigin` as origin's tips, their fetches and the ancestry reads (`remoteHeadTip`, `FetchWithArgs`, `isAncestorOrEqual`). Rereading it after each delete reruns `ls-remote` and fetches. That contradicts the same card's unchanged "So no path starts more git processes than today's code" (D2). Today nothing is read after `deleteWeftBranchOnRemote` or `deleteTaskBranchAtTip`.
   - Card 3 has the same problem: `FieldPair` is `inspectPair`'s read, and today `deleteWarpBranch`'s result is used directly with no re-inspection (`remove.go:307-310`).
   - Neither card says the reread copies only what the runner kept and reads no git. A field of its own, or a stated in-process-only reread, would fix both.

3. **LOW: wrong package in card 3's new Uses entry.**
   - Changed text: card 3 Uses, `internal/fabricengine_test#TestValidateWorktreeSlug`.
   - Summary: `slug_test.go` is in package `fabricengine`, so the glyph should be `internal/fabricengine#TestValidateWorktreeSlug`. That matches how the card already spells its other in-package test, `internal/fabricengine#TestRefuseDirtyWeftWorktree_AbsentIsNotARefusal`.
   - Evidence: `internal/fabricengine/slug_test.go:4` reads `package fabricengine`.

Note, not a finding: card 2 now has `deleteLeftoverUnderLock` set `entry.Error` itself, while card 5 has `RemoteWarpEntries` build `Error` from facts. That is consistent as long as card 5 is read as replacing card 2's interim engine code, which card 5's Edit of `deleteLeftoverUnderLock` covers.

Tool calls:
- `destroy.go:1470-1476`, the callers of `removeWorktreeLeftover`, and `slug_test.go`'s package clause. The context had no record of which runners return `ErrStrayPathKept` or of that test file's package.
