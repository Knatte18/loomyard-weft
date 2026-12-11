```yaml
lens: row-validity
outcome: reported
```

Task: the row-validity lens review of the plan in `_lym/plan`.

Findings:

1. LOW — Card 1, Tests (the `TestOutboundRead` subtest drop). The card says every message the dropped subtest posts, "an orch's plain mail, a knock-off and a program's line", is posted "as its first subtest already posts them". The first subtest, "MailFromOrchProgramAndReplyIsPostedToTheOrchsChannelOnceAndAcknowledged" (`internal/slackengine/outbound_test.go:124-141`), posts an orch's plain mail, a program's line and a `Kind: "reply"` message. It holds no knock-off line and no `TurnReply`-marked message.
   - The drop is still sound. Once `orchPostRefused` goes (`internal/slackengine/outbound.go:212`, `:244`), `outbound.postMessages` has no branch that reads a knock-off opener or the mark, so nothing goes unreached.
   - Fix: reword the card's claim to name what the first subtest covers, plain orch mail and a program's line, and say that no branch is left that tells a knock-off or the reply mark apart.

No other defect within this lens.
- Card 1's remaining rows hold:
  - the `TestHook` row "StopWithAutonomyOffForwardsAReplyWithNoAnswerPending" (`hook_test.go:104`) repeats the row at `:96`;
  - `hook_test.go:209-214` is the only user of `no-answer`;
  - `fakeHub.autonomous` is set only at `outbound_test.go:162`;
  - `RecordsRead` and the turn-end functions have no caller beyond `hook.go:238-272`;
  - the `postMessages` glyph covers lines 179-239, so the branch at 212 is inside it.
- Card 11's unparsable-Bolt step reaches the unread place with the level still read. `lookupWithPlace` returns at the first place whose own files set the key (`internal/dobbyengine/tasksetting.go:308-316`), so the pair's own `autonomy: full` decides the level before the Bolt file is read.

Tool calls:
1. grep of `hook_test.go` rows and the `outbound_test.go` subtests, plus the turn-end and `RecordsRead` users: the context held only the subagent's summary of these tests.
2. grep for `TurnEndsDirName`, `RecordsRead`, `ReadTurnEnd`, `WriteTurnEnd` and `TurnEndPath`, plus `outbound_test.go:120-160`: to confirm the deletions leave no other caller and to read the first subtest's messages.
3. grep for "turn-ends" and `RecordsRead`, plus quarry spans of `outbound.postMessages` and `outbound.read`: the subagent put the refusal branch in `outbound.read`, but card 1 names `postMessages`.
4. grep of the function list in `tasksetting.go`: to find how a place's own file is read, for card 11's unparsable-Bolt step.
5. `tasksetting.go:301-372`: to confirm that the level lookup stops at the pair's own file before reading the Bolt file.
