# Card 22 — area-slack-records

**Create:**
- `plan:internal/slackcli#AreaSlackSetupCmd` -> `func AreaSlackSetupCmd() *cobra.Command`
- `plan:internal/slackengine#forwardingOnIn` -> `func forwardingOnIn(geom Geometry, orch string) (bool, error)`
- `plan:internal/slackengine#ForwardingOnIn` -> `var ForwardingOnIn = forwardingOnIn`

**Edit:**
- `internal/hubgeom#SlackGeometry`
- `internal/hubgeom#SlackGeometryOf`
- `internal/hubgeom#TestSlackGeometry`
- `internal/slackcli#slackCLI.setup`
- `internal/slackengine#inbound.handle`
- `internal/slackengine#channelKeeper.ensure`
- `internal/slackengine#bridgeSender.sendOne`
- `internal/slackengine#bridgeReader.handleEnvelope`
- `internal/slackengine#relayStart`
- `internal/slackengine#wakeLoop.watch`
- `internal/slackengine#wakeLoop.diskCheck`
- `internal/slackengine#wakeLoop.wake`
- `internal/slackengine#outbound.postMessages`
- `internal/slackengine#bridgeReader.noticeChannels`
- `internal/slackengine#channelKeeper.retire`
- `internal/slackengine_test#TestForwarding`
- `internal/slackcli#beamSlugs`
- `internal/slackcli#receiverPaused`
- `internal/slackcli#orchProject`
- `internal/slackcli#mentionWindow`
- `internal/slackcli#orchPaused`
- `internal/slackcli#runRelay`
- `internal/configengine#Dirs`
- `internal/configengine#LoadOrTemplate`
- `internal/configengine#readLayer`
- `internal/testkit/envkit#nilLegal`
- `internal/creelcli#hubGeometry`
- `internal/creelcli#daemonAnswers`
- `internal/creelengine#Client.connect`
- `internal/creelengine#socketAnswers`
- `cmd/lym#newRoot`

**Extends:**
- `internal/hubgeom/doc.go`
- `internal/slackcli/doc.go`
- `internal/slackengine/doc.go`
- `internal/creelcli/doc.go`
- `internal/creelengine/doc.go`
- `internal/configengine/doc.go`
- `//pattern/PATTERN-cli-cobra.md`

**Uses:**
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`
- `internal/hubregistry#Records.Find`
- `internal/hubregistry#Records.RecordArea`
- `internal/areaengine#StateDir`
- `internal/areaengine#OpenBeneath`
- `internal/areaengine#DialBeneath`
- `internal/areaengine#Proc.IsAreaHub`

**Intent:** D12's split of an area hub's Slack records across the boundary, and D3's symlink rule for every host-side read and connect the relay and host creel make under an area hub.

`hubgeom.SlackGeometryOf`, for an area hub (`Proc.IsAreaHub`, so also once its area file is gone while a scope lives, or the process is inside its area), places
the setup file and the channel and bridge maps in `<area state dir>/slack/` (read-only inside, D6),
and the relay's log, state, lock, outbox, inbox and bridge notices and posts in `<area state dir>/relay/` (unreadable inside),
leaving the forwarding file in the hub and the bot tokens, socket lock, presence and peers in lym's credential directory, as today.
Each directory name is one named constant.
`hubgeom.SlackGeometry` takes an area hub's shortname from its area-registry entry (`Records.Find`), never its Bolt record, so the relay and every hub's socket holder (`slackcli`'s `liveHubGeometries`, through `SlackGeometryOf`) find an area hub's maps and inbox through the registry, never at hub-derived paths.

creel, host side: `creelcli.hubGeometry` outside an area, for an area hub, takes the hub's shortname and socket path from its area-registry entry (`Records.Find`) as it already does inside, never from the Bolt record or the host temp root, so the relay's creel mailbox (`newProgramMailbox` through `NewProgramClient`) reads no hub file (D12).
`creelengine.Client.connect` and `socketAnswers`, in a process outside every area, dial a creel socket through `areaengine.DialBeneath` under the creel root, the socket's path relative to it, so a link at a hub's socket directory or socket is never followed (D3); inside an area they dial as today, since the area's grants decide its connects.
`creelcli.daemonAnswers`, which `lym creel hubs` runs on every recorded hub's socket, dials the same way: outside every area through `areaengine.DialBeneath` under the creel root, as `socketAnswers` does.
`creelengine` imports `areaengine`, which imports no package that imports `creelengine`.

The relay reads the forwarding file, which in-area code writes, through a geometry-taking reader built on `areaengine.OpenBeneath` under the hub root, so a link at or above it is never followed (D3):
`forwardingOnIn` in place of `ForwardingOn` at `inbound.handle`, `channelKeeper.ensure`, `bridgeSender.sendOne` and `bridgeReader.handleEnvelope`, and the same reader's list form in place of `ReadForwarding` at `relayStart`, `wakeLoop.diskCheck`, `wakeLoop.wake`, `outbound.postMessages`, `bridgeReader.noticeChannels` and `channelKeeper.retire`;
for an area hub, `wakeLoop.watch` creates no directory, since the in-area `WriteForwarding` already makes the forwarding file's directory (`internal/slackengine/forwarding.go:56`), and opens that directory only through `areaengine.OpenBeneath` on the hub root with `O_RDONLY|O_DIRECTORY`, holds the descriptor for the watch's life and passes `watchOpen` its `/proc/self/fd/<n>` path, since `fswatch.Watch` takes a path;
a missing or linked directory makes `watch` return the error, and `run` then polls with `diskCheck` as it does when a watch cannot open (`relay.go:531-535`).
The `os.MkdirAll` at the inbox (`relay.go:525`) stays, since the inbox lies in the area state directory.
The relay never writes the forwarding file, since D12 makes it in-area-written, so `channelKeeper.retire` asks no `dropForwarding` for an area hub.
The relay's board, beam, pause and config reads (`orchProject`, `beamSlugs`, `receiverPaused` with its `orchPaused`, and `mentionWindow` among `runRelay`'s deps) open under the hub root through `OpenBeneath` too,
and so does the recorded-anchor read `lymcwd.NamedWorktree` makes when `runRelay` locates the prime and `receiverPaused` a beam's worktree.
The sites were found by searching every `ReadForwarding`, `ForwardingOn` and `ForwardingPath` use in `internal/slackengine` and every hub read in `internal/slackcli/wiring.go`'s `runRelay`, its body and its deps; `starter.ensure`'s forwarding read is in-area code, which card 23 routes through the verb.

The relay's read of `remind_after_min` (`mentionWindow`, through `slackengine.LoadConfig`) follows no link either (D12's Bound, D3), with configengine still the only reader of layer files (`PATTERN-config-layers`):
`configengine.Dirs` gains an opener seam, the field `OpenLayer *func(path string) (*os.File, error)`, nil meaning `os.Open`, through which configengine opens every layer file it reads to load a module; `readLayer`, which `LoadOrTemplate` reaches through `load` and `stackLayers`, is the function that opens them.
`Set`'s read of the layer it writes and `TemplateUnder`'s read stay plain opens, since the relay reaches neither.
`Dirs` holds the opener through a pointer, as it holds `Local`, so `Dirs` stays comparable: tests compare `Dirs` values with `!=` (`internal/shuttlecli/cli_test.go:1278`).
For an area hub the relay's wiring sets the opener to `areaengine.OpenBeneath` under the hub root, since configengine cannot import areaengine (areaengine imports reedengine, which imports configengine).
The seam tests that reflect over `Dirs` name the opener as a seam that is legal when nil: `envkit`'s `nilLegal` gains the row `ConfigDirs.OpenLayer`, the dotted path `NilSeams` reports for it, since `FullEnv` and every production wiring outside the relay leave it nil.
`ForwardingOnIn` is the test export in `export_test.go`.

`lym slack setup` refuses inside an area (`HostProc().Self()`), naming the way forward: `lym area slack-setup` from a host shell.
`AreaSlackSetupCmd` is `lym area slack-setup`, which `cmd/lym`'s `newRoot` mounts on the area command (`areacli` cannot import `slackcli`, which imports `areacli` through card 17's guard).
It takes `lym slack setup`'s `--operator` flag, refuses inside an area and over a hub that is no area hub, checks the user with Slack exactly as `setup` does, and writes the setup to the area hub's `<area state dir>/slack/`, so no agent changes whom the relay acts for.
Bound: it runs only host-side, over an area hub found from the cwd walk (`areacli.FindAreaHub`'s rule), and writes the setup file alone.

`PATTERN-cli-cobra`'s background gains its deviations from `<module>cli` importing `<module>engine` alone: `reedcli` (card 16), `creelcli`, `slackcli` and `machinecli` (card 17) import `areacli`, and `cmd/lym` mounts `slackcli`'s `AreaSlackSetupCmd` under `lym area`.
Its interactive-handoff exception gains `lym area attach-client` and the area branch of `lym reed attach` (card 16), which hand the terminal's stdio to tmux.

Tests:
`TestSlackGeometry`, tier0, gains rows under 0.05 seconds: an area hub's setup and maps lie under `<state>/area/<key>/slack/`, its relay files under `<state>/area/<key>/relay/`, and its forwarding file in the hub;
with an area-registry entry written through `RecordArea` under the test's state directory naming a shortname other than the hub's Bolt record's, the geometry's shortname is the registry's.
`TestForwarding`, tier0, gains a row under 0.05 seconds (D12's criterion, at the lowest tier that fits): with the hub's forwarding file replaced by a link to a file outside the hub, `ForwardingOnIn` reads nothing through it, answers off with the open's error, and that file is unchanged.

**ImpactSummary:** Slack geometry and host creel's geometry gain an area-hub branch; every relay-side forwarding and hub read, the slack config read through configengine's opener seam and host creel dials go through the symlink-safe helpers; `lym slack setup` refuses inside an area and the area module gains `slack-setup`; hubs without an area are unchanged.
