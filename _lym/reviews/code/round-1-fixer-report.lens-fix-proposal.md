```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's own proposals where the fixer carried them out.

1. **MEDIUM**: F3, `internal/shedengine/takeoverrun_integration_test.go`, row `ARunOriginEndedAndARunHandedOverAreBothSetAsideInOneReplay`
   - **Summary:** the proposed write through this hub's own board weakens the row, because the ended entry is no longer on origin only.
   - **Before:** `gitkit.CommitOnBare` put the done entry on origin's board branch while the local board checkout lacked it.
   - **Now:** `UpsertTask` plus `SetStatusPushed` on `h.hub.BoardDir()` leaves the local board HEAD and its upstream both holding `done`.
   - **What slips through:** `weftEndedByOrigin` reads `boardRepo.UpstreamSHA()` (`internal/fabricengine/pull.go:497`). A defect that read the local board HEAD instead would fail the old row and pass the new one. I did not check whether another test catches it.
   - **Fix:** write the entry through the board writer of a second clone (`hubforge.CloneSecond(t, h.hub)`, then `boardengine.LoadConfig` on its `BoardDir()`). Origin gets it and this hub's local board stays behind. Check that this hub's records fetch still updates the board's tracking ref, as the old row relied on.

2. **LOW**: F9, deletion of `ErrUnmergeableState`
   - **Summary:** a sandbox suite still names the deleted error's message as an outcome to watch for.
   - **Evidence:** `tools/sandbox/SANDBOX-FABRIC-SUITE.md:596` says "A non-ASCII conflict inside the fabric-managed tree must never abort as *conflicts outside the fabric-managed tree*." No code can produce that text now. The reviewer's fix and the earlier search (`.go` and `.md` for the type name and "unmergeable") missed this wording.
   - **Fix:** reword the line to say that such a conflict must not abort the merge, and that it is listed in `conflicts`.

I found no breakage in the proposals behind F4, F5, F6, F7, F8 or F10. For F8, the `fabriclayout.TakeoverEntry` literals left in `fabricengine` tests are request inputs or expected values, not hand-written records.

Tool calls (4):
- grep for `readEndedSet`: which production code reads origin's ended runs was not in my context.
- grep for takeover literals and the unmergeable wording: references outside the files already read.
- spans of `pull.go`, `SANDBOX-FABRIC-SUITE.md` and `codetipsettle_integration_test.go`: none of the three had been read.
- span of `pull.go` around `weftEndedByOrigin`: where the board tip comes from.
