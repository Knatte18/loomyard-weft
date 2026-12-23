```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the correctness of the code this fix changed. I found no wrong result and no broken caller; there is one LOW test gap.

**LOW: `internal/fabricengine/remove.go`, `readUnderLock` (the three added `LandsByAncestry` lines).** No test covers this wiring.
- If `facts.LandsByAncestry = err != nil || mergeTask` is deleted, the new `TestRemoval` and `TestTeardownChild` rows still pass, because they set the field by hand.
- I found no engine or integration test added for it, and the red-check broke only the `fabriccore` side.
- With the line gone, the F1 data loss is back: a merge task's branch is judged by its tree again and can be deleted, locally and on origin.

Traced with no finding:
- **F1:** the empty `LandedOn` skips `mergeChangesNothing` in both gate checks. After a normal landing the local beam holds the head, so teardown still deletes the branch. `localBranchesDoNotHold` is set only on the remote-branch sweep path, not on teardown.
- **F2:** `taskTipBeforeMergeIns` gives the right ref with no kept directory, with an empty `KeptTip` and with a kept tip. A read error is returned. The changed case fails with the old ref restored.
- **F3:** an entry from an older binary reads `MergeTask` false and falls back to the tree test. `Join` writes the whole new entry, so the field survives a rejoin.

Outside the finding above: `isBeamMergeTask` answers false, with no error, when the beam's origin record is absent. Removal would then use the tree comparison. I did not establish that a merge task can outlive that record.

Tool calls:
- `grep` for where `localBranchesDoNotHold` is set: the teardown gate's holder set depends on it, and my context did not show its callers.
- `grep` for its uses and doc comment in `internal/fabricengine`: the first search did not show which path passes it.
