```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set (F2 to F5) against its surroundings and the sets it had to cover.

Sets left unchecked: none.

1. **LOW.** Changed text: the doc comment of `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` in `internal/boardengine/statuspushed_integration_test.go`, left as it was.
   - **Summary:** the test now asserts that the push waits no backoff, and its doc comment does not say so.
   - **Evidence:** F5 added `if len(delays) != 0 { t.Errorf("SetStatusPushed() backoff delays = %v; want none", delays) }`. The comment lists only that the mark reaches origin before the call returns and that no board file is left uncommitted. `_lym/landing/summary.md` was updated to name the empty backoff.

2. **LOW.** Changed text: the new `boardengine-broad-flow-tests` clause in the preamble of `docs/research/test-git-call-sources.md`, and its copy in `docs/research/README.md`.
   - **Summary:** the clause credits the whole fall from 5,382 to 4,799 to three changes and leaves out other changes to the same package's git tests in the same diff.
   - **Evidence:** the summary's `## What changes` also lists `TestSync_CommitsEveryFileTheRenderOfABoardWriteMade` folded into `TestSync_Scenario`, and the dropped success row of `TestBoard_SetStatusPushed`. The preceding `battencli` clause marks such a case with "a fall that also holds other changes since that tree".

Tool calls:
- `grep` of `docs/research/git-call-census.md` for `boardengine` and hub sharing, to see whether a second study needed the same update. My context held only its index entry. It gives the 5,382 baseline, and the matched lines showed no hub-sharing recommendation, so I raise no finding.
