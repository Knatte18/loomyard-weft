```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, the test that would fail if it broke.

**Per behaviour, the test that pins it**
1. `startNoticeOrch` writes the orch strand and the `others` strands into reed's state, so creel knows those names and refuses any other. Pinned by `TestPRReviewGateFailureMail`: rows `ARefusalIsMailedToTheSessionOncePerHead` and `AClearedMailedHeadIsGatedAndMailedAgain` for known strands, row `AMailCreelRefusesHaltsAndRecordsNoMailedHead` for the refusal (`internal/loomcli/prreview_mail_integration_test.go:99-101`). All passed in the tier1 gate run.
2. A posted notice waits in the daemon's log. Pinned by `TestHaltNoticeSeams_CarryTheRunsAutonomy` and `TestVerifyBudgetNotice_NamesTheRun` in loomcli, and `TestNotifyRunParent_CarriesTheRunsAutonomy` in battencli (`internal/battencli/noticestamp_integration_test.go:91`). All read `postedEntries`. Nothing asserts that a mail stays undelivered, but no assertion rests on that.
3. `PlayOutside` binds `{session}` to the caller's session name. Pinned by the loomcli and battencli notice tests: the hub's reed sends `has-session -t =&lt;hub session&gt;`, and without the binding that call would go unanswered and fail at cleanup. This holds only while `NewHubDelivery` routes reed through the outside, which nothing pins (see F1).
4. `NewHubDelivery` and `wireShuttle` hand `outside` to `reedengine.NewOver`: **none** (F1).
5. A zero outside behaves as `reedengine.New`. Pinned by the existing `TestHubDelivery`, which calls `wireShuttle(..., reedengine.Outside{})` (`internal/creelcli/delivery_test.go:403`), and the creelcli smoke tests.
6. `PlayOutside` fails the test at cleanup on an unanswered call: **none** (F2).
7. `PlayOutside` skips on an operating system other than the recording's: none. It mirrors `PlaySession`'s untested skip and cannot be driven on Linux, so I raise no finding.
8. A session the kit builds binds `{session}` to `pr-session` when replaying. Pinned by the tier0 replay tests in `internal/testkit/tmuxrec/recordings_test.go`. Any call `PlaySession` binds wrongly goes unanswered there (lines 24, 109, 168), and they passed.
9. The recorder writes `{session}` in place of `pr-session` in calls, outputs and errors: **none** (F3).
10. `HubStrands` and `serveDaemon` move to `NewHubDelivery(hubPath, reedengine.Outside{})`. This is the same call as the old `newProductionHubDelivery` (row 5), with existing callers' tests unchanged.

**Findings**
- **F1. LOW, design.** Location: `internal/creelcli/delivery.go:60-75` and `:108`. Nothing pins that `NewHubDelivery` routes each worktree's reed through the `outside` it is given.
  - If the outside were dropped, reed would fall back to real tmux. The loomcli and battencli binaries run under `tmuxkit.Main` (`internal/loomcli/testmain_test.go:22`, `internal/battencli/testmain_integration_test.go:67`), where real `has-session` finds no server.
  - Reed would then report no session, the delivery maps that to not live (`delivery.go:345-346`), and every notice test would still pass.
  - `PlayOutside`'s cleanup checks only for unanswered calls (`internal/testkit/tmuxrec/session.go:228-232`), never that the replay answered any call.
  - Fix: assert in one notice test, or in a creelcli test of `NewHubDelivery`, that the replay answered a call, for example a `has-session` for the hub's session name.
- **F2. LOW, design.** Location: `internal/testkit/tmuxrec/session.go:218-234`. The cleanup failure on an unanswered call, which `PlayOutside`'s doc comment promises, has no test.
  - Fix: add a tmuxrec test that drives `PlayOutside` with a recorder `testing.TB`, makes one unrecorded call, and asserts the cleanup reports it.
- **F3. LOW, design.** Location: `internal/testkit/tmuxrec/session.go:97` and `record.go:236-248`. Nothing pins that the recorder now writes `{session}`.
  - `TestRecordings_RealTmux` compares only `Readings` (`internal/testkit/tmuxrec/recordings_realtmux_test.go:92`). The hand-edited calls in `testdata/*.json` are never checked against what the recorder produces.
  - A wrong placeholding would show only when someone records again.
  - Fix: make the tier2 test compare the calls too, or the fields that carry `{session}`.

Tool calls:
- One grep, for the `TestMain` and `tmuxkit.Main` setup of loomcli and battencli, to see whether dropping the outside would fall back to real tmux silently. The manifest did not cover their test mains.
