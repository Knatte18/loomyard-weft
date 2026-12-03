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
- `internal/slackengine#LoadConfig`
- `internal/slackengine_test#TestForwarding`
- `internal/creelcli#hubGeometry`
- `internal/creelengine#Client.connect`
- `internal/creelengine#socketAnswers`
- `cmd/lym#newRoot`

**Extends:**
- `internal/hubgeom/doc.go`
- `internal/slackcli/doc.go`
- `internal/slackengine/doc.go`
- `internal/creelcli/doc.go`
- `internal/creelengine/doc.go`
- `//pattern/PATTERN-cli-cobra.md`

**Uses:**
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
`creelengine` imports `areaengine`, which imports no package that imports `creelengine`.

The relay reads the forwarding file, which in-area code writes, through `forwardingOnIn`: `areaengine.OpenBeneath` under the hub root, so a link at or above it is never followed (D3); `inbound.handle`, `channelKeeper.ensure`, `bridgeSender.sendOne` and `bridgeReader.handleEnvelope`, every relay-side reader, call it in place of `ForwardingOn`.
`slackengine.LoadConfig`, for an area hub, reads each hub-side layer file of the slack module through `OpenBeneath` under the hub root before it decodes it, so the relay's read of `remind_after_min` follows no link (D12's Bound, D3).
`ForwardingOnIn` is the test export in `export_test.go`.

`lym slack setup` refuses inside an area (`HostProc().Self()`), naming the way forward: `lym area slack-setup` from a host shell.
`AreaSlackSetupCmd` is `lym area slack-setup`, which `cmd/lym`'s `newRoot` mounts on the area command (`areacli` cannot import `slackcli`, which imports `areacli` through card 17's guard).
It takes `lym slack setup`'s `--operator` flag, refuses inside an area and over a hub that is no area hub, checks the user with Slack exactly as `setup` does, and writes the setup to the area hub's `<area state dir>/slack/`, so no agent changes whom the relay acts for.
Bound: it runs only host-side, over an area hub found from the cwd walk (`areacli.FindAreaHub`'s rule), and writes the setup file alone.

`PATTERN-cli-cobra`'s background gains its deviations from `<module>cli` importing `<module>engine` alone: `reedcli` (card 16), `creelcli`, `slackcli` and `machinecli` (card 17) import `areacli`, and `cmd/lym` mounts `slackcli`'s `AreaSlackSetupCmd` under `lym area`.

Tests:
`TestSlackGeometry`, tier0, gains rows under 0.05 seconds: an area hub's setup and maps lie under `<state>/area/<key>/slack/`, its relay files under `<state>/area/<key>/relay/`, and its forwarding file in the hub;
with an area-registry entry written through `RecordArea` under the test's state directory naming a shortname other than the hub's Bolt record's, the geometry's shortname is the registry's.
`TestForwarding`, tier0, gains a row under 0.05 seconds (D12's criterion, at the lowest tier that fits): with the hub's forwarding file replaced by a link to a file outside the hub, `ForwardingOnIn` reads nothing through it, answers off with the open's error, and that file is unchanged.

**ImpactSummary:** Slack geometry and host creel's geometry gain an area-hub branch; every relay-side forwarding read, the slack config read and host creel dials go through the symlink-safe helpers; `lym slack setup` refuses inside an area and the area module gains `slack-setup`; hubs without an area are unchanged.
