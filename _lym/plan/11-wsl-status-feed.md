# Card 11 — A WSL distribution reads its Windows host's tailnet status

**Create:**
- `lymnet/tailnet/feed.go`
- `plan:lymnet/tailnet#ErrStaleFeed` -> `var ErrStaleFeed = errors.New("tailnet: the status feed of the Windows host is missing or older than three minutes")`
- `plan:lymnet/tailnet#WriteFeed` -> `func WriteFeed(path string, status io.Reader) error`
- `plan:lymnet/tailnet#ReadFeed` -> `func ReadFeed(path string, now time.Time) (Status, error)`
- `plan:lymnet/tailnet#Installed` -> `func Installed() bool`
- `plan:lymnet/tailnet#Reader` -> `func Reader(feedPath string, hiddenSource bool) func(ctx context.Context) (Status, error)`
- `plan:lymnet/farmserve#runTailnetFeedMode` -> `func runTailnetFeedMode(host Host, args []string) int`
- `plan:lymnet/peerengine#TailnetFeedMode` -> `const TailnetFeedMode = "tailnet-feed"`
- `plan:lymnet/peerengine#TailnetFeedTask` -> `const TailnetFeedTask = "lym tailnet feed"`
- `plan:lymnet/peerengine#Dirs.TailnetFeedPath` -> `func (d Dirs) TailnetFeedPath() string`

**Edit:**
- `lymnet/tailnet/doc.go`
- `lymnet/tailnet_test#TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers`
- `lymnet/peerengine#windowsSetupScript`
- `lymnet/peerengine#farmLogonCommand`
- `lymnet/peerengine#renderWindowsSetupScript`
- `lymnet/peerengine#checkWindowsSteps`
- `lymnet/peerengine#RootSteps`
- `lymnet/peerengine#WindowsSetupRevision`
- `lymnet/peerengine#SetupRecord`
- `lymnet/peerengine#StartRequest`
- `lymnet/peerengine#Start`
- `lymnet/peerengine#LackingRootSteps`
- `lymnet/peerengine/doc.go`
- `lymnet/peerengine_test#TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`
- `lymnet/peerengine_test#TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`
- `lymnet/peerengine_test#writeSetupRecordFile`
- `lymnet/peerengine_test#TestTheRootStepsShellScriptsParseAndTheFarmWindowOutlivesAFailingWatch`
- `lymnet/peerservice#Discovery`
- `lymnet/peerservice#Discovery.Run`
- `lymnet/peerservice#Discovery.exchange`
- `lymnet/peerservice#Discovery.hostAddress`
- `lymnet/peerservice#loop.refresh`
- `lymnet/peerservice#loop.kicked`
- `lymnet/peerservice#loop.admits`
- `lymnet/peerservice/doc.go`
- `lymnet/peerservice_test#startPair`
- `plan:lymnet/peerservice_test#TestJoinedMachinesLinkAndNoOtherDoes`
- `lymnet/peerservice_test#TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser`
- `lymnet/farmserve#RunMode`
- `lymnet/farmserve#runPeerServiceMode`
- `lymnet/farmserve#meetOnTestAddresses`
- `lymnet/farmserve/doc.go`
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#runJoin`
- `plan:internal/peercli#readyMachine`
- `internal/peercli#runList`
- `internal/peercli/doc.go`
- `internal/peercli#newHarness`
- `internal/peercli#TestPeerJoin`
- `docs/gate-farm.md`
- `pattern/PATTERN-peer-join.md`
- `pattern/PATTERN-lym-files.md`

**After:**
- `4-join-with-a-role`
- `7-peers-learned`
- `9-join-round-and-release-key`
- `10-join-over-ssh`

**Intent:** D4 whole: a WSL distribution learns peers by dialling them from its host's status, and records no caller the port proxy hides.

**The feed.** The Windows script registers a second task, `TailnetFeedTask`, apart from the logon task.
Its action pipes `tailscale status --json` of the host into `wsl.exe -d <distro> -u <operator> --exec <lym> farm tailnet-feed`, once, and ends.
It runs through `cmd /c` in a hidden window, so no PowerShell pipe re-encodes the bytes.
Its triggers are the operator's logon and a repetition of one minute, each run is stopped after one minute, and the script starts it once itself.
`checkWindowsSteps` refuses a `lym` path no Windows line can carry, as it does for the distribution's name.
The mode `lym farm tailnet-feed` reads standard input up to 4 MB, refuses what `tailnet.Parse` does not read, and writes the file atomically.
It takes no argument, and a refused feed leaves the earlier file.
`ReadFeed` answers `ErrStaleFeed` for a missing file and one older than three minutes by its modification time.
`farmLogonCommand` keeps its single run and its text; only the comment that calls it the one task changes.

**The script's two forms.** `RootSteps` and `SetupRecord` gain `Farm`.
Without it the script holds the feed task and the step that points the discovery port at WSL, at once and at every logon,
and none of the steps for the memory, the farm user, the SSH port or the farm window.
`LackingRootSteps` names the Windows script when the record farms and the setup record says it set up no farm.
It names the script too when the recorded revision is older, which asks every WSL farm for one more run.
`WindowsSetupRevision` rises by one.
A setup record without the member reads as the feed form.
The farm window test and the rows of a machine that farms set `Farm`, the latter through `writeSetupRecordFile`.

**The service.** `Discovery.WSL` becomes `HiddenSource`, true in WSL while no `tailscale` is installed in the distribution.
`runPeerServiceMode` sets it once at its start, and with it `Status` reads the feed.
Both that mode and the join's `askRound` seam in `productionDeps` take their status from `tailnet.Reader`,
so the first round of a WSL machine reads the feed too.
A distribution with its own `tailscale` behaves as any other machine.
With `HiddenSource`:

- It listens on the distribution's address as today and dials the feed's peers each round as any machine does.
- An accepted connection never vouches: `LearnPeer` gets a sighting the status does not vouch for, so a proven known key is served,
  a blocked key is told of the block, and any other caller is told what message 2 holds and the word unlearned.
- `ErrStaleFeed` dials no one, closes no link and keeps every entry; the round says so once in the log, and `lym peer list` names the feed,
  with `schtasks /run /tn "lym tailnet feed"` on the Windows host as the way forward, else the Windows script once more.
  On an own-user machine, which gets no Windows script, the log and `lym peer list` name `lym peer join --ssh <destination>`
  or a `tailscale` of its own in place of the feed, after which the peer service must start again,
  by `systemctl --user restart` of its unit.
- `hostAddress` is the host's tailnet address from the feed, so the word of a WSL farm names a destination whichever side dialled.

**The join.** On a WSL machine with no `tailscale` of its own, no own-user mode, no `--own-user`
and no Windows setup record of the revision that brings the feed or a later one,
the join writes the script and stops before its question, recording no role; the operator runs the script and then the join again.
The form is the full one with `--farm-for` other than `none`, else the feed form.
This replaces the condition of card 4, which looked for a farm user, so a send-only WSL machine joins with no farm user and records no mode.
A WSL farm paired today stops there too and is asked for the script, before its old peers go.
`Start` takes a joined record out of its `Exception`, so `readyMachine` keeps and starts the peer service there.
The `deps` seam `ownTailscale`, `tailnet.Installed` in production and false in `newHarness`, answers whether the distribution has its own.
On one that lacks the farm user, a later `--farm-for` is recorded, and the full script is printed as the lacking root step.
An own-user WSL machine with no `tailscale` gets no script; the join names `lym peer join --ssh <destination>` as its way to link.

`pattern/PATTERN-lym-files.md` adds the status feed file to the bullet of the peers directory,
and says there that any WSL machine that gets the Windows script holds it, where it says a farm machine in WSL.
The sentence on the farm window's script then names a farm machine in WSL itself, since the feed form writes none.

Tests:

- `TestJoinedMachinesLinkAndNoOtherDoes`, tier1: two services with `HiddenSource`, whose status scripts list each other and whose listeners see one proxy address,
  link by dialling, and a third caller through that address leaves both records as they were. A stale status keeps the entry and learns no one.
- `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`, `tier0`: the full script registers exactly two tasks and still carries no peer data;
  the feed form registers both and holds no farm user, memory or SSH port step.
- `TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`, `tier0`: a feed-form record on a machine that farms lacks the Windows script.
- `TestTailnetStatusHoldsDiscoveryToItsOwnUsersUntaggedPeers`, `tier0`: a feed written, read back, aged past three minutes, and one that does not parse.
- `TestPeerJoin`, `tier0`: a new WSL machine with `--send` writes the feed form and records no role; with the setup record there it joins and its peer service starts; one with a setup record of an earlier revision is stopped as a new one is.

The `tier0` rows add under 0.4 seconds together.
The feed task's run on a real Windows host is held by review alone, as the logon task's is; `docs/gate-farm.md` says how to check it with `lym peer list`.
What it lets through: a process of the operator's own user can write the feed file and so name an address to dial.
That user already holds the peer record and every key.

**ImpactSummary:** Every WSL farm runs its Windows script once more; the peer service in WSL dials, and records no caller it cannot place.

**Commit:** 11: feed a WSL distribution its host's tailnet status
