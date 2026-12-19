# Card 21 — slackengine-retry-rules

**Create:**
- `plan:internal/slackengine#failingWindow` -> `func failingWindow(failingKey, key string, failingSince, now time.Time) (since time.Time, givenUp bool)`
- `plan:internal/slackengine#owedAfterFailure` -> `func owedAfterFailure(err error, now time.Time) (owed bool, notBefore time.Time)`
- `plan:internal/slackengine#refusalDrops` -> `func refusalDrops(refusals int) bool`
- `plan:internal/slackengine#pastMachineRetention` -> `func pastMachineRetention(posted, now time.Time) bool`
- `plan:internal/slackengine#TestRetryRules` -> `func TestRetryRules(t *testing.T)`

**Edit:**
- `internal/slackengine#inbound.retryOrGiveUp`
- `internal/slackengine#inbound.attempt`
- `internal/slackengine#bridgeReader.givenUp`
- `internal/slackengine#outbound.refused`
- `internal/slackengine#bridgeSender.postRefused`
- `internal/slackengine#bridgeReader.handleEnvelope`

**Uses:**
- `internal/slackengine/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** Move the retry cap and hold over attempts and times in the inbound, outbound and bridge-out paths, and the bridge reader's retention reaction, into pure functions, per D1 to D3.

- `failingWindow` is the rule `inbound.retryOrGiveUp` and `bridgeReader.givenUp` both hold: a new failing key starts its window at now; a failure is given up once its window is `retryWindow` old.
  Each method keeps its own fields, answer, log and return values, and calls the rule.
- `owedAfterFailure` is `inbound.attempt`'s hold of a failed read: a Slack API refusal or `errChannelRefused` is not owed, since retrying does not clear it;
  a rate limit is owed from now plus its `RetryAfter`; any other failure is owed at once, with a zero `notBefore`.
  `attempt` keeps its read, clears or re-owes the read as the rule says, and returns as today.
- `refusalDrops` is the cap `outbound.refused` and `bridgeSender.postRefused` both hold: a message's refusal count at `refusalCap` or more drops it.
  Each keeps its own count, record write and drop action.
- `pastMachineRetention` is `handleEnvelope`'s first check: a message posted longer than `creelengine.MachineInboundRetention` before now is passed with no notice.

The bridge sender's holds stay where they are: `bridgeSender.hold` records a hold and sends its notice once per episode and decides nothing, and the reasons that lead to it are reads made at its call sites, which `TestBridgeSend`'s flow holds.
`bridgeReader.deliver`'s drop of a daemon refusal is `creelengine.IsDaemonRefusal`, creel's own check, and stays in the bridge-in flow (D1's bound).
The reads and their order do not change (D2).
Each rule stays in the file of its loop or reader, and no file joins `unboundedWaitFiles`, since none holds a wait.

`TestRetryRules` is a tier0 table test in the new internal test file `internal/slackengine/retryrules_test.go`, four sub-tables with literal times, counts and errors:
a new key, the same key inside and at the window's end, a key change restarting the window;
an API refusal, a refused channel, a rate limit with its `RetryAfter` and a transport error;
counts below, at and over the cap;
a message posted inside retention and one posted before it.
The retention rows build their post times from `creelengine.MachineInboundRetention` as an input, so they pin the slack reader's reaction and not creel's value, and assert literal booleans.
It adds about 0.1 seconds to one tier0 run.
D6 deletes `internal/slackengine`'s re-checks of creel's own retention value in card 24; the retention reaction itself is held here.

**ImpactSummary:** Six unexported loop methods call four new pure rules in their own files; the loops, waits, records and exported constructors stay as they are.
