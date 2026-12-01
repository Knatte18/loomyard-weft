```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the F2–F6 change set (`SettleRefused`, `failDoneWriteOf`, the new subtests, the `settledAgain` table).

**Finding 1 (LOW):** `SettleRefused` in `internal/runpusher/parent.go`, the F6 change
- Summary: no test pins the new return. When no refusal stands, `SettleRefused` now returns only `clearRecordedGap`'s result and drops `unsettled`.
- Evidence: the fixer made the change as the review proposed and added no test. No red-check was possible for it, since the earlier `SettleRefused` subtests all pass either way.
- Behaviour trace: with the landing still standing and an unsettled done write, the old code returned `owed`. The new code returns nil, and the landing stays in the entry.
- Caller: `settleIfRefused` in `internal/beamcli/dobbydeps.go` now logs nothing for a cleared refusal. That matches what F6 asked for. The next pusher tick retries the done write, because `hasParentWork` sees the standing landing.
- The fixer-report should list F6 as not red-checked.

**Finding 2 (LOW):** `failDoneWriteOf` and the two tests that use it, `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError` and `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`
- Summary: the tests assert only that the done write fails, not why.
- Evidence: the helper edits `board.json` in the board's working tree and leaves it uncommitted and dirty. The intended cause is the `ghost` dependency refused by `validateWrite`. An error from the dirty tree in `PullThenCommitWritten` would satisfy both tests equally.
- The red-check does show the error is real and is not `ErrTaskNotFound`. It does not show which cause fired.
- No wrong result follows, so this stays LOW.

**Checked, no finding:**
- **F2 (`IntervalS == 120`):** the red-check with `parent.go:668` returning nil produced 60s, so the assertion discriminates.
- **F3:** the red-check with the skip disabled failed the test.
- **F4:** the red-check with the swallow-all-errors break failed the test.
- **F5 (`offOrigin` row):** the red-check with `landingSettled` ignoring origin failed the test. The row records no landing beforehand, so the one-landing count can't hold by default.
- **`failDoneWriteOf` round trip:** top-level unknown keys survive through `json.RawMessage`, and numbers keep their value through `map[string]any`.
- **`SettleRefused` error paths:** the `held.record` error still returns before `unsettled` is considered.

Throwaway repositories created: none.

Further tool calls: none. The context already held every changed file and the gate output.
