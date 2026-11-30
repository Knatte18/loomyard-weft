```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds, I looked for the test row that would fail if the behaviour broke.

**Per behaviour, the test that pins it**

- **`beam.halt_chase_min`**: a set value resolves, and 0 is refused naming the key in full. Pinned by `config_test.go` rows "a halt_chase_min of 25 resolves as set" and "a halt_chase_min of 0 is refused naming the key in full". The default of 10 is pinned by `defaultsWith`.
- **`childHalt`**:
  - facts from the halt entry: `TestReadNoticeChild_HaltFacts/TheHaltEntryTheRecordNamesCarriesTheFacts`
  - facts from the stop record: `AFailedStopWithNoHistoryEntryReadsTheRecordsFacts`
  - a fold reads none: `AFoldThatClearedTheEntrysFactsReadsNone`
  - a stop-key mismatch reads none: `TheNextTransitionReadsNone`
  - a closed stop reads none: `AClosedStopReadsNone`
  - a running child reads none: `ARunningChildReadsNone`
  - an unreadable record, a missing record, and a history index out of range: none.
- **`readNoticeChild` setting `child.Halt`**: none. The new test calls `childHalt` directly.
- **Operator-verdict post**:
  - under true, false and full: `TestSevereHalts_OperatorVerdictIsPosted` rows
  - a second key: `ASecondHaltOfTheRowGetsAKeyAndAPostOfItsOwn`
  - restart: `ARestartedDobbyDoesNotPostAgain`
  - orch verdict not posted: `AnOrchVerdictIsNotPosted`
  - the post line's `waiting:` clause when `child.Error` is set: none.
- **Halt-stall chase**:
  - once after the interval: `TestSevereHalts_StallChase/AHaltWithSettleOrchIsChasedOnce…`
  - names `lym loom resume`: `AParentDecisionAfterTheHaltNamesLymLoomResume`
  - restart: `ARestartedDobbySendsNoChaseAgain`
- **Stall post under full**: `UnderFullTheStallIsPostedOneIntervalAfterTheChase`. The orch line while the button is off: `WithTheSlackButtonOffThePostsLineAlsoGoesToTheOrch`.
- **Chase end events**:
  - transition: `ATransitionEndsTheChase`
  - pause: `APausedRunIsNeverChased`
  - hold after the chase: `AHoldAfterTheChaseGetsNoSeverePost`, but only through `pause.Covered` while the batten state stays `running`
  - revive: `ARevivedDriverEndsTheChase`
- **Driver-stall chase**: `ADeadDriverPastItsCapIsChasedOnce`.
- **Send failures**: none for any of them.
  - Slack post fails, then retried next tick
  - chase `Orch` fails, then retried
  - the orch line fails after the stall post
  - `Reach` errors, then the line goes to the orch
  - `Notice` fails for the reach warning
- **Memory lifetime**: none for any of them.
  - a run leaving the listing clears its memory
  - a child that is not found clears it
  - a level read error keeps it
  - state or config unreadable skips the tick
  - a run whose batten state is `paused` (the real hold path) and its lift
- **Reminders**:
  - each interval: `TestSevereHalts_RemindersStopAtTheEndEvent/AnOpenHaltPostIsRemindedOfEachInterval`
  - stop when the run leaves the halt: `RemindersStopOnceTheRunLeavesTheHalt`
  - stop on a driver revive: `RemindersOfADeadDriverStallStopOnceItIsRevived`
  - presence returning clears `lastPostReminders`: none
  - a reminder post failing: none
- **Reach warning**:
  - once per episode: `TestSevereHalts_SlackReachWarning/OneWarningPerEpisodeWithTheButtonOff`
  - no operator: `NoOperatorConfiguredWarnsUnderFull`
  - warns again after the cause clears and returns: `TheCauseClearedAndReturnedWarnsAgain`
  - none under false: `NoneWhileAutonomyIsOff`
  - a reach read error, a failed notice retried: none
- **Beamcli wiring**: none for any of them.
  - `decisionRecordedAfter`: missing record reads false, mtime compared
  - `dobbySlackReach`: button and operator read
  - `severeDeps`
  - `slackProgramPost`
- **Slack mention**:
  - from an orch and a program: `TestOutboundRead_SevereHaltPostMentionsTheOperator/FromAnOrchAndFromAProgram`
  - dedup within the window: `ASecondPostOfTheSameSlugAndKeyWithinTheWindowMentionsNoOne`
  - past the window: `TheSameKeyPastTheWindowMentionsAgain`
  - the keyless rules: the two keyless rows
  - a distinct halt: `ADistinctSecondHaltOfTheSlugWithinTheWindowMentions`
  - other lines carry none: `OtherOperatorLinesAndRemindersMentionNoOne`
  - none for these: no operator configured mentions no one; a failed post records no mention; a window read failure means no window; a multi-line body parsed by its first line; a mention on a post dropped while the button is off.
- **`slackcli` `MentionWindow` reading `slack.remind_after_min`**: none.

**Findings**

1. MEDIUM, design. `internal/dobbyengine/severe_test.go` (`newSevereHarness`, every seam returns nil). The send-failure paths have no test.
   - The doc comments of `severeRun` and `chaseStall` promise a failed Slack post or chase is "tried again on the next probe tick". Nothing pins it.
   - Also unpinned: the orch line sent after a stall post, the `Reach` error routing in `chaseStall`, and a failed reach-warning `Notice` being retried.
   - Evidence: `internal/dobbyengine/severe.go` `severeRun` Slack error branch, `chaseStall` (Orch error return, Reach `err == nil &amp;&amp; reach.ButtonOn`, the final Orch Warn), `warnSlackReach` Notice error branch. The fakes never return an error.
2. MEDIUM, design. `internal/dobbyengine/severe_test.go`. The memory-lifetime branches have no row:
   - `severeHalts` clearing the memory of a run that left the running listing, including a batten state of `paused`, which is the real hold path
   - `severeRun` returning `SevereState{}` for a child that is not found
   - a `Level` error keeping the recorded memory
   - an unreadable state record or config skipping the tick

   `AHoldAfterTheChaseGetsNoSeverePost` sets `pause.Covered` while the run stays `running`, so it never reaches the listing-clear branch, and the hold's lift is not covered. Evidence: `severe.go` `severeHalts` loop `run.State != runStateRunning || run.CancelMarker` and the "left the running listing" loop; `severeRun` `if !found { return SevereState{} }`.
3. MEDIUM, design. `internal/beamcli/dobbydeps.go` `decisionRecordedAfter`, `dobbySlackReach`. No test covers these.
   - `decisionRecordedAfter` has its own logic: a missing decision record reads false, and the mtime is compared with `since`.
   - `dobbySlackReach` builds the reach from the forwarding file and the setup's `OperatorID`, and a missing setup reads no operator.

   A grep of all `_test.go` files for both names returned nothing.
4. MEDIUM, design. `internal/slackengine/severemention_test.go`. No row covers these:
   - a missing configured operator (`due` returns false)
   - a failed or `errNoOpenChannel` post leaving the mention unrecorded, so the retry mentions
   - a failed `MentionWindow` read meaning no window
   - a multi-line body parsed by its first line only

   Evidence: `severemention.go` `due` `operator == ""`, `window` error branch, `severeHaltHeader` `strings.Cut(body, "\n")`; `outbound.go` `postMessages` calls `record` only after `postTo` succeeds. Every test body is a single line, and the harness always has `testOperator`.
5. LOW, design. `internal/battencli/dobbynotice.go` `readNoticeChild` (`child.Halt = childHalt(...)`). The assignment itself is uncovered: `TestReadNoticeChild_HaltFacts` calls the helper `childHalt` directly, so dropping the assignment fails no test. Its rows also miss three branches of `childHalt`: an unreadable stop record, no stop record, and `HistoryIndex` out of range.
6. LOW, design. These have no row:
   - `remindOfWaits` clearing `lastPostReminders` when the presence is not away, so a return reminds at once (`waitreminder.go` `clear(d.lastPostReminders)`)
   - the severe post line's `; waiting:` clause in `severeHaltLine`
   - the `slackcli` wiring of `MentionWindow` to `slack.remind_after_min` (`internal/slackcli/wiring.go` `runRelay`)

Tool calls:
- Grep of the `_test.go` files for the new beamcli wiring functions, the `MentionWindow` uses, and the `SlackReachWarned` and `Severe` state fields. My context did not show whether any test outside the diff covers them.
