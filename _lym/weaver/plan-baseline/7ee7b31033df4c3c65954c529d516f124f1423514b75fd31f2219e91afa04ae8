# Card 23 — area-slack-relay

**Create:**
- `plan:internal/areaengine#supervisor.slackRelay` -> `func (s *supervisor) slackRelay(peer Peer, req Request) Answer`
- `plan:internal/areacli#SupervisedRelay` -> `func SupervisedRelay(hubPath string) bool`
- `plan:internal/slackengine#StarterWithArea` -> `func StarterWithArea(s Starter, inside func() (bool, error), relay func(action string) error) Starter`

**Edit:**
- `plan:internal/areaengine#supervisor.handle`
- `plan:internal/areaengine#SuperviseConfig`
- `plan:internal/areacli#superviseCmd`
- `internal/slackengine#starter`
- `internal/slackengine#productionStarter`
- `internal/slackengine#starter.ensure`
- `internal/slackengine#StopRelay`
- `internal/slackcli#slackCLI.relayCmd`
- `internal/slackcli#slackCLI.relay`
- `internal/slackcli#runRelay`
- `internal/slackcli#slackCLI.away`
- `internal/slackcli#slackCLI.status`
- `internal/creelcli#slackBridge.SendReady`
- `internal/creelcli#slackBridge.RelayPostReady`
- `internal/slackcli#slackCLI.start`
- `internal/slackcli#slackCLI.login`
- `internal/slackcli#slackCLI.setPresence`
- `internal/slackcli#slackCLI.promptHook`
- `internal/slackcli#slackCLI.replyHook`
- `internal/slackcli#slackCLI.barLine`
- `internal/slackcli#slackCLI.toggle`
- `internal/slackcli#slackCLI.forwardingOn`
- `internal/beamcli#waitReminderDeps`
- `internal/orchengine#WithPresence`
- `internal/slackengine_test#TestEnsureRelay`
- `plan:internal/areacli_test#TestAreaCLI`
- `plan:internal/areacli_test#TestArea`

**Extends:**
- `internal/areaengine/doc.go`
- `internal/areacli/doc.go`
- `internal/slackengine/doc.go`
- `internal/slackcli/doc.go`
- `internal/creelcli/doc.go`
- `internal/beamcli/doc.go`
- `internal/orchengine/doc.go`

**Uses:**
- `internal/areaengine#DialInside`
- `internal/areaengine#ReadRecord`

**Intent:** D12: an area hub's Slack relay runs outside the area as the supervisor's child, and in-area code reaches it only through the `slack-relay` verb.

`supervisor.slackRelay` serves four actions.
`start` starts `<lym> slack relay --hub-path <hub> --prime <prime> --area-supervised` as the supervisor's own host-side child, in working directory `/`, logged and reaped, its pid kept in the record; a live relay makes it a no-op.
The prime is a single path element naming a directory directly under the hub root, refused otherwise, naming the way forward: run `lym slack start` from a pane of the hub's prime.
`stop` ends that child (TERM, then KILL after the grace, through its pidfd); `lym area stop` ends it with the supervisor's scope.
An area process ends the relay only through the verb, since Landlock's signal scope refuses its signal.
`presence` sets the machine's presence for the hub's own orchs, host-side, in lym's credential directory.
`status` answers whether the relay is configured, its relay state, the machine's presence and which machines it bridges, never a token.
areaengine reaches none of Slack's records itself, since `slackengine` and `hubgeom` both import areaengine:
`SuperviseConfig` carries the relay's start argv and three funcs, `relayStatus`, `setPresence` and `relayConfigured`, which `superviseCmd` wires in areacli from `slackengine` and `hubgeom.SlackGeometryOf`/`hubgeom.SlackMachine`, so areaengine imports neither package.

`slack relay --area-supervised` registers no `runproc` record (`runRelay` skips `deps.Register`), and its `--hub-path` passes card 17's `GuardPath` only when `SupervisedRelay` holds:
the process's parent pid is the pid the area's supervisor record names (`ReadRecord` of the hub's area state directory, which no area process can write).
Any other `--area-supervised` start is refused naming the way forward: start the relay through `lym slack start` from a pane of the hub's server.
The relay reads its tokens from lym's credential directory, which the area cannot read.

Inside an area: the relay `starter` gains two seams, `inside func() (bool, error)` and `relay func(action string) error`; `productionStarter` sets them to `HostProc().Self()`'s answer and a `slack-relay` call through `DialInside`, and nil, as `NewStarter` leaves them for the tests, reads as outside.
`starter.ensure`, which `EnsureRelay` and `EnsureRelayWhileAway` both run, asks `relay("start")` inside an area and spawns nothing; `StopRelay` asks the verb's `stop` inside and signals nothing.
`lym slack away` sets presence through `presence`; `lym slack status` and creel's `SendReady` take configuration and relay state from `status` and read no relay or token file.
Every other in-area reader and writer of the credential and relay files does the same, asking `status` (configured, relay live, presence) or `presence` through the verb in place of `RequireConfigured`, `RelayLive`, `ReadPresence` and `WritePresence`:
creel's `slackBridge.RelayPostReady`, `lym slack start` and `lym slack back` (`slackCLI.start`, `setPresence`), the turn-end hooks (`promptHook`, `replyHook`), the status bar and its toggle (`barLine`, `toggle`, `forwardingOn`), dobby's reminders (`waitReminderDeps`) and `orchengine.WithPresence`.
The set is every caller of `slackengine.RequireConfigured`, `RelayLive`, `ReadPresence`, `WritePresence` and `ReadCredentials` outside the relay;
of the rest, `starter.ensure` is routed above and `lym slack setup` refuses inside an area (card 22).
`lym slack login`, which reads and writes the tokens in lym's credential directory, refuses inside an area (`HostProc().Self()`) the same way, naming the way forward: `lym slack login` from a host shell outside every area hub;
its pane refusal does not cover a plain shell window of the hub's server.
A failed verb call carries `DialInside`'s way forward: `lym area stop`, then `lym area start`, from a host shell.
Outside an area nothing changes.
Bound: the verb starts only the relay of the supervisor's own hub with fixed arguments, and answers no token; D16's docs (card 25) state what the relay does in Slack on area-written input.

Tests:
`TestEnsureRelay`, tier0, gains a row under 0.05 seconds: a starter built through `StarterWithArea` (an `export_test.go` helper that sets the two seams) with `inside` answering true and a recording `relay` sends `start` and makes the fake spawn see no call.
`TestAreaCLI`, tier1, gains a subtest: `lym slack relay --hub-path <hub> --area-supervised` started by the test, whose pid no supervisor record names, refuses naming the way forward and registers nothing.
`TestArea` gains subtests (D12): the relay started through `slack-relay start` from a pane runs as the supervisor's child outside the area, with no `runproc` record, and `slack-relay stop` ends it; `cap-memory` refuses the relay's pid (card 15's row);
a cross-machine post and `lym slack away` work from a pane, and an operator message reaches the area hub's orch while another hub's relay holds the socket, these three skipping, naming the missing login, when the machine has no Slack credentials.

**ImpactSummary:** The relay's start, stop, presence and status, and every other in-area reader of Slack's credential, presence and relay files (creel's relay posts, `lym slack start` and `back`, the turn-end hooks, the status bar and toggle, dobby's reminders and the orch prompt's presence), gain an inside-area route through one supervisor verb and two starter seams nil in tests; `lym slack login` refuses inside an area; the relay verb gains a supervisor-only flag; outside an area every path is unchanged.
