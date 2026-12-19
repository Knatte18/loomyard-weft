```yaml
lens: fix-claims
outcome: reported
```

Task: check, under the fix-claims lens, that each claim the fix added or rewrote holds against the code at HEAD.

Two findings, both LOW. Everything else checked holds.

1. LOW — D3, in "`Board.writePushed`'s `b.skipGit || b.skipPush` branch (`internal/boardengine/board.go:487`)". The line number is off by one. The branch sits at `board.go:488`; grep shows `488:	if b.skipGit || b.skipPush {`. The reviewer's fix carried the 487 in.

2. LOW — D3, in "`t.Setenv` panics under a parallel ancestor (`statuspushed_integration_test.go:183`)". This line number is also off by one. Line 183 is a bare `//`, and the "Not parallel: each step sets the environment, which a parallel ancestor forbids." comment is on line 184. The reviewer's fix carried this one in too.

Claims I checked that hold:
- **D3 call sites:**
  - `commitBoardWriteAndPush` is called only from `holdwrite.go` (lines 89, 188, 222 and 254) and `registrysetter.go:160`, so "only the hold and registry writers call" it holds.
  - The skip branches of `SetOwners` (`ownerset.go:190`) and `writePushed` both call `bolt.CommitWritten` directly.
  - `SetStatusPushed` calls `writePushed` at `board.go:435-436`.
- **D4 builders:**
  - `newSmokeHub` is used by the tier3 `smoke_llm_test.go` and the tier2 `smoke_tmux_test.go`.
  - `newBrokerHub` builds on `newSmokeHub` at `:158`, and `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` calls it at `smoke_broker_test.go:670`.
  - `newStubbedDelivery` builds no hub.
- **D5 daemon state:** `startDaemon` hands `creelengine.Run` its options at `:411-441`. The fake clock's `After` appends to `waits` and never drops one, so "each fake clock keeps every wait it was handed" holds.
- **D5 placement:** every subtest line I checked holds — the pairs at `:780`, `:823` and `:851`, `parentLive` at `:833`, the lock at `:864-873`, the bridge at `:2268`, the planted journals, the clock waits, `Interrupts` at `:945`, `SetInterruptError` at `:1777`, the `orchRig` steps and the literal ids.

Throwaway repositories created: none.

Tool calls:
- One grep for the callers of `commitBoardWriteAndPush`, the line of `writePushed`'s skip branch, the callers of `newBrokerHub` and lines 183-184 of `statuspushed_integration_test.go`. My context held none of these exactly; the earlier `sed` output carried no line numbers.
