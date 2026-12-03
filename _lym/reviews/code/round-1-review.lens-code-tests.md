```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

Each critical behaviour and the test that pins it:
- **Unlisted file past the cap fails, and a file at exactly 1000 lines passes.** `TestFileLength_FailuresNameTheFix` rows `UnlistedPastCap` and `UnlistedAtCap` (`cmd/lym/filelength_test.go:145-146` in the diff, `002-cmd-lym.diff:145-146`).
- **Listed file that grows past its entry fails.** Row `ListedGrew` (`002-cmd-lym.diff:148`).
- **Listed file that shrinks below its entry fails until the entry is lowered.** Row `ListedShrankStillPastCap` (`002-cmd-lym.diff:149`).
- **Listed file that shrinks to the cap must leave the list.** Row `ListedShrankToCap` (`002-cmd-lym.diff:150`).
- **Ratchet entry whose file is gone fails.** Row `ListedGone` (`002-cmd-lym.diff:151`).
- **Listed file at its entry passes.** Row `ListedAtEntry` (`002-cmd-lym.diff:147`).
- **The real tree's files match the cap and the ratchet, and the scan is not vacuous.** `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` with `scankit.RequireFloor` (`002-cmd-lym.diff:123-134`).
- **`lineCount`'s branch for a last line without a newline.** No test. This is not a critical behaviour: every gofmt'd file ends in a newline, and getting it wrong can only miscount by one line. So it is no finding.

The diff adds one guard test and one table-driven test of the failure rules.
The guard cannot reach the failure branches, because it scans only the real tree, so the table test is not redundant.
Its expected strings are literals, not derived from the code under test.
No narrow tests are left that one broad test could hold.

Findings: none.

Tool calls: none.
Throwaway repositories created: none.
