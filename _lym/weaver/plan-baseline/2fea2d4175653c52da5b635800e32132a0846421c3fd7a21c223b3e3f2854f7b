# Card 5 — drop-slack-operator-only

**Edit:**
- `internal/stopclass#actionOrder`
- `internal/stopclass#actionTable`
- `internal/stopclass_test#TestDecide_ActionRows`
- `internal/slackcli#slackCLI`
- `internal/slackcli#wireProduction`
- `internal/slackcli#runRelay`
- `internal/slackcli#slackCLI.replyHook`
- `internal/slackcli/doc.go`
- `internal/slackcli#TestHook`
- `internal/slackcli#harness`
- `internal/slackcli#newHarness`
- `internal/slackengine#Hub`
- `internal/slackengine#outbound.postMessages`
- `internal/slackengine/doc.go`
- `internal/slackengine_test#fakeHub`
- `internal/slackengine_test#fakeHub.hub`
- `internal/slackengine_test#TestOutboundRead`
- `internal/creelengine#PostTags`
- `internal/slackengine/geometry.go`
- `docs/overview.md`
- `contracts/orchrole/orch-role.md`
- `contracts/orchrole/role-slack.md`

**Uses:**
- `internal/creelengine/doc.go`

**Delete:**
- `internal/stopclass#ActionSlackOperatorOnly`
- `internal/slackcli#orchAutonomous`
- `internal/slackcli#slackCLI.endTurn`
- `internal/slackcli#slackCLI.answerPending`
- `internal/slackcli#hookActionNoAnswer`
- `internal/slackcli#TestReplyHookUnderAutonomyPostsOnlyAnAnswerToTheOperator`
- `internal/slackcli#steppedClock`
- `internal/slackcli#steppedClock.Now`
- `internal/slackcli#steppedClock.After`
- `internal/slackcli#TestWireProduction_OrchAutonomousReadsFullAsOn`
- `internal/slackengine#outbound.orchPostRefused`
- `internal/slackengine#outbound.noticeRefusedPost`
- `internal/slackengine/turnend.go`
- `internal/creelengine#LogEntry.RecordsRead`

**After:**
- `4-decide-takes-a-reading`

**Intent:**
Drop the `slack-operator-only` row and every read of it, so Slack posting is the same at every level as it is at `off` today (the decision record's "Added after Discussion" entry, which drops D5's narrowing).
An orch's mail for `<shortname>:SLACK` is posted, and each turn's final reply goes to the channel while the presence is slack and the orch's button is on.
Knock-offs and their reminders keep their own posting and mention unchanged.
The card follows card 4, which moved both reads of the row to the new `Decide` signature like every other caller; it removes them before any later card gives the row an enforcement.

stopclass.
`ActionSlackOperatorOnly` goes, with its entry in `actionOrder` and its row in `actionTable`; no other row changes.

The turn-end hook (`internal/slackcli`).
`slackCLI.orchAutonomous` goes, with its doc, and `wireProduction` stops filling it; `wiring.go` drops its `stopclass` import, which no other line uses.
`replyHook` no longer reads the autonomy or a pending answer: an empty reply, any presence but slack, and an orch whose button is off send nothing, and every other reply is posted as today.
Its doc drops the halts-or-full sentence and "records the turn end".
`endTurn` and `answerPending` go, and with them `hookActionNoAnswer`, since `replyHook` was their only caller.
The turn-end file existed only for `answerPending`: `internal/slackengine/turnend.go` goes whole (`turnEndRecord`, `TurnEndPath`, `ReadTurnEnd`, `WriteTurnEnd`).
In `internal/slackengine/geometry.go` the constant `TurnEndsDirName` goes with its doc line, and the free-standing comment above the file-name constants, which no member's span holds, says a hub in a closed area keeps only the forwarding file there, no longer the turn-end files.
`creelengine.LogEntry.RecordsRead` goes, since `answerPending` was its one caller (search `grep -rn "RecordsRead()" --include=*.go internal cmd`).
The hook still posts with `PostTags{TurnReply: true}`: the mark stays as the record that a post is the hook's reply, and `PostTags`' doc drops its second line, which says the relay posts at halts and full only with the mark.
Dropping the mark itself reaches creel's journal and protocol, which the decision record does not touch, so it stays.
`slackcli/doc.go` drops the lines on the turn-end file, the pending answer and the autonomy read at each turn's end, and says the post carries creel's reply mark without saying the relay reads it.

The relay (`internal/slackengine`).
`Hub.OrchAutonomous` goes with its doc, and `runRelay` in `internal/slackcli` stops setting it.
`outbound.postMessages` drops its `orchPostRefused` branch and the doc line naming it, and `orchPostRefused` and `noticeRefusedPost` go.
`slackengine/doc.go` drops the three lines that say the relay at halts or full posts an orch strand's message only as a knock-off or the hook's reply and answers any other with a `[slack relay]` notice.
`RelayNoticePrefix` and `creelengine.ParseKnockOffHeader` keep their other users.

What it lets through, and its bound: an orch's own post to `<shortname>:SLACK` that is no knock-off is posted at `halts` and `full`, as it is at `off` today.
It still passes the slack button, the tented sessions' daily Slack budget creel holds, and the relay's other checks, which this card leaves as they are.
D3's rule that a report line never goes to Slack as a post of its own stays in the role text, which card 15 writes.

Prose.
`docs/overview.md` drops the two sentences in its Slack section that say the hook at `halts` or `full` posts a reply only after an operator message, and that the relay at those levels posts an orch's mail only as a knock-off or the hook's mark;
the block between the `lym:autonomy-table` markers drops the row, so `TestOverviewAutonomyTable_MatchesTheRenderer` stays green.
`contracts/orchrole/orch-role.md`'s "Reaching Slack" section drops "Post nothing else to `<shortname>:SLACK`: at `halts` and `full` the relay refuses anything else you post there.";
its last line says lym posts each turn's final text to your channel while the presence is slack, so a turn that answers the operator ends with the answer, and that anything else the operator asks to be sent to Slack goes to `<shortname>:SLACK` with `lym creel post`.
It keeps the knock-off, held, split-ready and merge-ready lines and the rule that a status line stays in the pane.
`contracts/orchrole/role-slack.md` drops the lines that say at `halts` and `full` lym posts only the reply after the operator's mail and the relay refuses anything but a knock-off, a held line, a split-ready and a merge-ready notice;
its next line loses "At `off`," and holds at every level.
`docs/research/no-fake-other-modules/mail-board.md` names `orchAutonomous` in a study's record of its time, and stays as it is.

Tests.
The removal relies on the tests that already pin posting at `off`: `TestHook`'s row "StopForwardsTheTrimmedReplyToTheSlackProgramMarked" and the orch-mail rows of `TestOutboundRead`.
`TestDecide_ActionRows` drops the row's line, which card 4 gave the `closedCells` set; its completeness check against `Actions()` then holds.
`TestHook` drops its `autonomous` column and the line that copies it, and its row "StopWithAutonomyOffForwardsAReplyWithNoAnswerPending", which repeats "StopForwardsTheTrimmedReplyToTheSlackProgramMarked" once no level reads.
`harness` drops `autonomous`, and `newHarness` stops filling `orchAutonomous`.
`TestReplyHookUnderAutonomyPostsOnlyAnAnswerToTheOperator` goes: every step it holds pins the pending-answer rule this card removes.
`steppedClock`, its one user's clock, goes with it.
`TestWireProduction_OrchAutonomousReadsFullAsOn` goes: it pins only the seam this card removes.
`TestOutboundRead` drops its subtest "AtFullAnOrchsMailPostsOnlyAsAKnockOffOrTheHooksReplyAndAProgramsAsToday"; its first subtest, "MailFromOrchProgramAndReplyIsPostedToTheOrchsChannelOnceAndAcknowledged", already posts an orch's plain mail and a program's line, and once the refusal goes `outbound.postMessages` holds no branch that tells a knock-off opener or the reply mark apart, so no behavior the dropped subtest reached is left unpinned.
`fakeHub` drops `autonomous`, and `fakeHub.hub` stops setting `OrchAutonomous`.
The card adds no test and widens none, so it adds nothing to one tier0 run.

**ImpactSummary:** one table row and the two Slack reads of it go, with the turn-end file and the pending-answer read that served only the narrowing; the relay and the hook post as they do at `off` today; three tests and one subtest that pinned the narrowing go, and the role, overview and package docs lose its text.
