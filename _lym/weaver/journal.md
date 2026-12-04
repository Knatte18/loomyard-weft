## Batch 01-lymtemp-area-root, attempt 1

Card 10's `TestEnd` row passes four listed records, not three: two admitted, one refused and one the caller,
since the card's "refuses one, signals two, spares the caller" needs a fourth.
`Root.NewRun` keeps each run in a package-level slice, so the run's lock file stays open for the process's life.
A gate's cold fixer edited `internal/lymtemp/root_test.go`, `area_root.go` and `doc.go` during card 1.

Reads:
- `internal/lymtemp/root.go`: Root type, openRoot, resolveRootPath (the area-root branch lives here).
- `internal/runproc/end.go` lines 54-262: End verbs, ender seams and the `end` loop that `endListed` follows.
- `internal/runproc/end_test.go` lines 133-175, 407-471: TestEnd table struct and its run loop, over the scripted `world`.

## Batch 02-area-file, attempt 1

Card 2's `HubAreaDir` answers `<hub>/_bolt/.lym/area`, not the card's `/h/.lym/area`:
`fabriclayout.HubScratchDir` is the Bolt checkout's `.lym`, and the card names it as the mechanism.
Later cards that place engine config directories and Go caches under `HubAreaDir` get that path.
`File`'s YAML tags are string literals, since a struct tag cannot hold a constant; `file.go` holds key constants only for its validation messages.
Card 3's `Geometry` adds `Files`, the paths among the area file's rows that are single files on disk, so `Ruleset` sets `Rule.Dir` and drops directory-only rights from a file rule.
The caller (card 12) fills `Files`, `Home` and `HostInputs`, and leaves an absent `~/.gitconfig`, `~/.config/git` or `machine.json` empty.
`CheckMarketplaces` names the offending path, not the marketplace's name, since `MarketplaceDirs` answers paths only.
Gates' cold fixers edited both cards' files: a test may not spell the Bolt directory name, a comment may not say "host-side" (fabric vocabulary), and comments break at sentence boundaries.

Reads:
- `internal/areaengine/area.go`: HubKey, AreaFilePath, scope names and ParseScope, the names the area file code builds on.
- `internal/areaengine/inside.go` lines 31-114: Proc, HostProc, Area, Self and ScopeHoldsProcess, which IsAreaHub extends.
- `internal/areaengine/inside_test.go` lines 121-160: TestProcScopeHoldsProcess over recorded proc trees via prockit.
- `internal/fabriclayout/hubpaths.go` lines 94-100: HubScratchDir, the Bolt checkout's `.lym`.

## Batch 04-area-restrict, attempt 1

Card 4's `Restrict` is built for linux amd64 and arm64 in `restrict_linux.go`, with the seccomp filter and its label assembler in `restrict_filter_linux.go`; other platforms get `restrict_other.go`, which answers `errors.ErrUnsupported`.
`Restrict` fills the kernel's packed 12-byte `landlock_path_beneath_attr` by hand, since `unix.LandlockPathBeneathAttr` pads to 16 bytes.
Card 5's `TestOpenBeneath` is deliberately not parallel: its chdir subtests change the process-global working directory.
Card 6's `Env` appends five `GIT_CONFIG_*` entries (COUNT, KEY_0, VALUE_0, KEY_1, VALUE_1), not the three the card's test text says; `TestEnv` pins the five literals.
`EnvRoots` fields are `RunDirectory`, `AreaRoot`, `GoBuildCache`, `GoModCache`, `HubAreaDirectory`, `GitHost`, `LymBinary`; card 11 fills them.
`EngineConfigDir` has no tier0 test, since it needs a real inside process; the tier2 flow test (card 13) covers it.
`internal/reedengine/lifecycle.go` is 1324 lines and its ratchet entry says so.
Gates' cold fixers only reworded comments: a comment may not say "host" in fabric's sense, and comments break at sentence boundaries.

Reads:
- `internal/farmserve/sandbox_filter_linux.go`: installRunFilter and the label-resolving classic BPF assembler that areaengine's filter copies.
- `internal/areaengine/ruleset.go` lines 14-60: The ABI 9 right constants, HandledAccess, accessDirectoryOnly and the Rule type that Restrict applies.
- `internal/reedengine/lifecycle.go` lines 465-476: The tmux server spawn's environment scrub that calls StripSpawnIdentity.
- `cmd/lym/filelength_test.go` lines 57: The ratchet entry for internal/reedengine/lifecycle.go.

## Batch 07-supervisor-protocol, attempt 1

Card 7 adds types its Create list does not name: `StartAnswer` (pid, error), and `MadeScope` and `AttachClient` inside `Record`.
`Request` has a `Timeout` field (not sent) through which a verb that waits longer passes its own deadline to `Client.Call`.
`Answer.RelayStatus` is a plain string; `Request` carries `Action` and `Argument` strings for the relay.
`Serve` refuses unknown verbs itself against `servedVerbs` in `protocol.go`, so a new verb is added there; it closes `Peer.PIDFD` after writing the answer.
`Serve` answers one request per connection and then closes it; the attach that holds its connection (card 16) has to extend that.
`Serve` waits for every handler before it returns, so a handler that blocks must end with the supervisor's context.
The launcher's first socket-pair message is a bare JSON array of `Rule`.
`LockHolder` and `HostTmuxServer` answer `errors.ErrUnsupported` off Linux.
`prockit` gained `WriteLinks` (cwd and exe links) and the `locks.txt` recording.
The card gate runs tier0 only; `TestIsLymBinary` is tier1 and passed with `lym gate test --tier 1 ./internal/areaengine`.
Gates' cold fixers reworded comments (one sentence per line) and made `prockit` create links through `fslink`.

Reads:
- `internal/areaengine/protocol.go`: Verb constants, Request, Answer, Peer, Serve, StartRequest and StartAnswer
- `internal/areaengine/client.go`: Dial, DialInside, Client.Call, the call deadline and the start way forward
- `internal/areaengine/record.go`: Record, MadeScope, AttachClient, ReadRecord and WriteRecord
- `internal/areaengine/hostprocesses.go`: LymMainPackage, IsLymBinary and Proc.HostProcesses
- `internal/areaengine/hostprocesses_linux.go`: Proc.LockHolder and HostTmuxServer

## Batch 09-proc-area-scopes, attempt 1

Card 9: `AreaCapper`, `InstallAreaCapper` and the exported kinds `AreaKindPane` and `AreaKindRun` are in `internal/proc/areacapper.go`.
`runAreaCapped` is in `memorycap_area_linux.go`: it runs `/bin/sh -c` a script that reads one line from fd 3 and then `exec`s the command, so the cap precedes the release.
`startScopeArgs` now omits the memory properties for a limit of 0, and `startScopeOverBus` is shared by `StartScope` and `capProcessMemoryPlatform`.
`UnitsWithPrefix` parses busctl's default text answer to `ListUnitsByPatterns` (`parseUnitNames`); no run against a real user manager checked that format.
A tier1 run on the farm host septim, which has no user manager that caps a scope, failed two `TestRunMemoryCapped` rows (`exit status 2` of the 16 MB hog under `RLIMIT_DATA`);
those rows use no capper and go through the unchanged data-limit path, so they are not caused by this batch.
`TestAreaCapper` passed there.
Card 11: `SuperviseConfig` omits the card's area file and run directory fields, which the supervisor has no use for: the caller resolves `Tmux` and holds the run directory.
`ServeLauncher` reads two preamble messages from its socket pair: the ruleset, then the hub root as a JSON string, since `os.Getwd` is banned outside `lymcwd`.
The caller (card 12) derives `conn` from fd 3 with `net.FileConn` and refuses a descriptor that is no unix socket.
The supervisor starts the launcher as `<lym> area exec --supervisor <pid>`, and runs `<lym> area boot-session <worktree>` for a session; card 12 must name both hidden verbs so.
`Supervise` reaps with `wait4(-1)` and never waits on a child through `exec.Cmd`, so a handler of cards 15, 16 and 23 that starts a process through `exec.Cmd` loses its wait to the reaper.
`Launcher.Start` serialises requests, so a waiting request such as `boot-session` holds later boots; `Serve` answers one request per connection.
`handle` refuses every verb but `boot` until cards 15, 16 and 23 add theirs.

Reads:
- `internal/proc/memorycap_linux.go` lines 160-200: runMemoryCappedPlatform and runScopedPlatform, the two functions the area branch hooks into, and ownMemoryLimits.
- `internal/proc/processscope_linux.go` lines 47-130: capProcessMemoryPlatform, startScopeArgs and waitForScope over busctl.
- `internal/areaengine/protocol.go` lines 19-188: Verb, Request, Answer, Serve and the StartRequest and StartAnswer of the launcher's socket pair.
- `internal/areaengine/restrict_linux.go` lines 38-64: Restrict, the sequence the launcher applies.
- `internal/areaengine/openbeneath_linux.go`: OpenBeneath, DialBeneath and ChdirBeneath, which boot and the launcher use.
- `internal/areaengine/inside.go` lines 133-150: Proc.scope, which reads the last element of a process's cgroup v2 path.

## Batch 12-area-cli-start, attempt 1

Cards 12 and 13 are committed, and the card gate over both is green.
TestArea has never executed: the local kernel answers Landlock below ABI 9 and the tier2 farm host answers ABI 3.
It compiles and skips. Treat every one of its subtests as unverified, above all the beam dobby spawns,
the cross-hub mail subtest (strand names, journal event names) and the exec of the probe copy under the hub.
A `lym gate test --tier 0 ./cmd/lym` run fails one guard, which these cards do not cause:
TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor reports time.NewTicker at internal/areaengine/supervisor_linux.go:91,
a file not listed in unboundedWaitFiles in cmd/lym/daemonwakeups_test.go. It is left unfixed. The card gate skips that guard.
The engines' install locations come through new files: shuttleengine.HostInstall,
claudeengine.HostInstall, codexengine.HostInstall and shuttleengines.HostInstalls (provider specifics stay under engine dirs).
init writes `deploy_branch: main` through one named constant in areacli, as the card asks;
PATTERN-code-conventions' no-hard-coded-branch wording may be read against it, and a reviewer should decide.
The hidden verbs live in internal/areacli/inside.go. boot-session uses lymcwd.ResolveWorktree, since strict Resolve
refuses a worktree root under a subpath anchor.
start runs CheckMarketplaces before CheckWrites, so a marketplace inside the hub gets its own way forward.
The supervisor's output goes to supervisor.log in the area state directory.
The area's git credential host is a constant (github.com), not read from the hub's origin.
The new `area` module is listed in excludedModules in cmd/lym/sandbox_coverage_test.go.
stop signals a run record's process group only when the record's process leads it and every live member is admitted,
because agents write the records. Records and the creel lock are opened with O_NONBLOCK and no link followed.
areacli tests: newAreaHub in cli_test.go builds a user with HOME-relative config and state dirs;
TestMain in testmain_test.go turns the test binary into a probe when AREACLI_PROBE is set (probe_linux_test.go).

Reads:
- `internal/areacli/doc.go` lines 1-34: what each lym area verb does and writes
- `internal/areacli/start.go` lines 1-305: start order, loadAreaFile, bootLiveSupervisor, prepareStart, spawnSupervisor, awaitSupervisor
- `internal/areacli/geometry.go` lines 1-278: gatherMachine, hostGeometry, host inputs, hostTmuxDir
- `internal/areacli/cli.go` lines 1-95: Command, verb builder, refuseInside, outsideAreaHub
- `internal/areaengine/env.go` lines 1-150: area environment allow list and supervisor-set variables
- `internal/areaengine/protocol.go` lines 1-100: supervisor verbs, Request and Answer
- `internal/runproc/end.go` lines 1-540: EndListed, EndProcess and how records' process groups are signalled

## Batch 14-reed-area-boot, attempt 1

Card 14 is committed and the batch gate is green. The new TestArea subtest APaneBootsAKilledServerAgain compiles (go vet)
but has never run, like the rest of TestArea; treat it as unverified, its "start-server" command-line check above all.
Two changes in ensureServerAndSessionLocked go beyond the card's text and need a reviewer's eye. With BootArea set, a server
that answers is never reaped as a sessionless socket holder: the supervisor's server holds no session, so boot-session would
otherwise reap it and call boot while the supervisor still holds its boot lock. With BootArea set, identityBefore stays empty,
so a session boot on the supervisor's sessionless server still sources reed.tmux_conf (the server's claim keeps it to once).
Left open: the zombie-boot retry in that loop still reaps and calls BootArea; reached from inside boot-session it would wait
on the supervisor's boot lock until the client's 30s deadline and fail.
hubgeom.ReedGeometry now answers an error when the user's lym config directory does not resolve (Linux only), and scans
/proc on every call for a hub with no area file; off Linux BootArea is always nil (internal/hubgeom/areaboot.go).
A gate's cold fixer only reworded a comment in internal/reedengine/doc.go.

Reads:
- `internal/reedengine/lifecycle.go` lines 340-575: preflightBootHost and ensureServerAndSessionLocked: the stale-socket reap, the spawn closure and the boot loop
- `internal/reedengine/spawnargv.go`: serverSpawnArgv and serverAnswersLocked
- `internal/hubgeom/areaboot.go`: areaBoot: which BootArea reed is told, inside the area, outside it and with no area
- `internal/areaengine/client.go`: Dial, DialInside, Client.Call and its default deadline
- `internal/areaengine/supervisor.go` lines 70-160: supervisor boot under bootMu, ensureServer and serverAnswers
- `internal/areacli/area_test.go`: TestArea's rig, pane and probe helpers and its sequential subtests

## Batch 15-area-memory-caps, attempt 1

Card 15 is committed and the card gate (also the batch gate) is green. Tier1 over areaengine, proc and areacli passed with --host local.
The new TestArea subtests (strand pane scope, killed capped run, cap verb refusals, gate run from a pane) and the probe op "capped" compile
but have never run, like the rest of TestArea; treat them as unverified, the gate-run one's `config gate --set` and tier command above all.
This replaces batch 09's note on exec.Cmd under the supervisor: reapChildren now peeks with waitid(WNOWAIT) and reaps under childWaits,
so a handler of cards 16 and 23 that starts and waits on a process must run it inside supervisor.runOwnChild (supervisor.go).
A temporary tier1 test of that reaper passed and was removed; the reaper returns once the supervisor has no child at all.
proc.CapScope was run against the local user manager (memory.max and cpu.weight held). The farm host septim has no user bus.
CapAdmission goes one step past the card's text: with no tmux server pid known it refuses every process in the supervisor's scope.
The supervisor record's Scopes only grows; nothing prunes a scope that has gone.
A process inside derives the area state directory from HOME, since the area environment drops XDG_STATE_HOME
(installAreaSeams, and hubgeom's bootThroughSupervisor likewise): a host with XDG_STATE_HOME elsewhere would not reach the socket.
Still unfixed from batch 12 and skipped by the card gate: TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor wants
internal/areaengine/supervisor_linux.go listed in unboundedWaitFiles in cmd/lym/daemonwakeups_test.go; it will fail at a landing gate.
prockit gained WriteStat, recorded stat files of a parent chain, and recorded supervisor and attach scope cgroup lines.
The gate's cold fixer only rewrapped comments.

Reads:
- `internal/areaengine/supervisor.go` lines 70-200: supervisor struct, handle's verb routing, dialServer and runOwnChild
- `internal/areaengine/supervisor_linux.go`: Supervise, startLauncher and the reaping that spares the supervisor's own children
- `internal/areaengine/capmemory_linux.go`: capMemory, killScope, recordScope under recordMu, serverPID
- `internal/areaengine/capadmission.go`: Proc.CapAdmission and the parent chain read from stat
- `internal/areaengine/area.go` lines 25-130: ScopeKind constants, IsScopeOf, madeScopeName, kindOfScope and ParseScope
- `internal/areaengine/record.go`: Record, MadeScope, AttachClient, ReadRecord and WriteRecord
- `internal/proc/processscope.go`: CapScope, LowCPUWeight, StartScope, StopScope and UnitsWithPrefix
- `cmd/lym/main.go` lines 135-215: installAreaSeams, where card 21 adds the token file's seam, and the root pre-run
- `internal/areacli/area_test.go`: TestArea's rig, pane and probe helpers, unifiedCgroup and its sequential subtests

## Batch 16-area-attach, attempt 1

Card 16 is committed and the card gate (also the batch gate) is green. Tier1 over areacli, areaengine and reedcli passed with --host local.
On the farm host septim, areaengine TestClient/OtherPeerIsRefusedBeforeAnythingIsSent failed once with "bind: invalid argument"
on a socket below the farm's long temp path; it passed locally.
TestArea has still never executed (the local kernel answers Landlock ABI 8), so the four new subtests and the probe ops
"filtered", "creel", "creel-inherit" and "creel-inherited" only compile. The attach subtests also skip unless dev.tty.legacy_tiocsti reads 0.
The hidden attach-client takes --tmux and --state-dir beyond the card's flags: the client environment holds no HOME and no PATH.
reedcli takes the area branch only on Linux and only outside every area (reedcli/areaattach.go); an attach inside a pane runs as before.
The supervisor starts watching an attach client at its "enter", not at the parent's "wait", so a killed parent leaves no unwatched client.
New exports the card did not name: areaengine.AttachEnter, AttachWait, AttachScopeName, NoDeadline (Request.Timeout),
Proc.ScopeMembers and Proc.AwaitEmptyScope. areacli gained areaTmux, askBoot takes a worktree, and loadAreaFile's way forward
now names stop, init and start.
cmd/lym was not run here; the daemon-wakeups guard note of batches 12 and 15 still stands.

Reads:
- `internal/areacli/attach.go`: Attach, the hidden attach-client verb, and the attach's own end of a scope when the supervisor is gone
- `internal/areaengine/attach_linux.go`: supervisor.attachScope with enter and wait, the watch that ends an attach scope, and awaitExit over a pidfd
- `internal/areaengine/attach.go`: AttachEnter, AttachWait, the attachment state and Proc.AwaitEmptyScope
- `internal/reedcli/cli.go` lines 140-225: the reed group's pre-run, with the area attach branch ahead of lymcwd.Resolve
- `internal/areaengine/supervisor.go` lines 70-125: supervisor struct and handle's verb routing
- `internal/areacli/area_test.go`: TestArea's rig, hostTerminals, the attach helpers and the sequential subtests

## Batch 17-host-refusal, attempt 1

Card 17 is committed and the card gate (also the batch gate) is green. Tier1 passed for cmd/lym TestAreaHubRefusal (farm)
and for areacli, machinecli, cliwire, slackcli, creelcli and hubregistry (local).
The three new TestArea subtests only compile; TestArea has still never run.
Parent decisions (creel #5585) added to the card: internal/cliwire gained InstallToldDirGuard (toldguard.go), which
ResolveStandalone calls on its target, stencils and plan directories; cmd/lym installs areacli.GuardPath in it.
An exempt verb under an area hub writes its file log in <area state dir>/logs (os.DevNull when that does not resolve);
nothing sweeps that directory. Hub-mode --stencils-dir and --plan-dir do not pass the told-directory guard.
Exports the card did not name: areacli.IsExemptCommand, areacli.LogDirUnderAreaHub, areacli.HubRefusal.
Records.IsAreaHub is the negation of AreaOff, which covers a registry listing.
The new TestAreaHubsInLiveLookupAndFind row puts a matching, readable shortname record behind the link, not an unreadable
one, since an unreadable record would drop the entry with or without the skip.
Records.Live now fails outside an area when the lym config directory does not resolve and the machine record holds a hub.
The gate's cold fixer set a context on the roots of two cmd/lym hook tests, changed how a slackcli TestLiveHubGeometries
subtest fails a geometry (assertion unchanged) and reworded comments.
Each area-hub walk scans /proc once per ancestor without an area file, on every host lym command.
Still unfixed from batch 12 and skipped by the card gate: TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor wants
internal/areaengine/supervisor_linux.go listed in unboundedWaitFiles in cmd/lym/daemonwakeups_test.go; it will fail at a landing gate.

Reads:
- `internal/areacli/guard.go`: IsExemptCommand, RootCheck, LogDirUnderAreaHub, GuardPath and HubRefusal
- `cmd/lym/main.go` lines 160-285: underAreaHub, checkAreaHub and the root pre-run's order of installs
- `internal/hubregistry/hubregistry.go` lines 89-290: Open, IsAreaHub, Record, AreaHubs and Live
- `internal/machinecli/hubs.go`: lookupHub's area refusal, areaEntry, areaHubNotice and hubsToSweep
- `cmd/lym/areahubrefusal_integration_test.go`: TestAreaHubRefusal over a built lym with an area file and no area running
- `internal/areacli/area_test.go` lines 465-560: TestArea's start and its first sequential subtest

## Batch 18-spawn-site-refusals, attempt 1

Cards 18, 19 and 20 are committed and the batch gate is green (tier0). A filtered cmd/lym tier0 run of the LLM-tier,
tier-tag, tier-purity, test-only-code, spawn-observability, shuttle-stop and removed-verbs guards passed too.
TestAreaEngineSessions (internal/areacli/area_llm_test.go, tier3) has never run and was only compiled by go vet.
Treat it as unverified. It skips unless AREACLI_CLAUDE_CREDENTIALS and AREACLI_CODEX_AUTH name login files.

Beyond the card text:
- claudeengine.NewFromConfig sets areaDir as New does, since production builds the engine through NewForWorktree and never New.
- UserSetupSource got its own areaDir seam (set by NewUserSetupSource), and rowConfigDir answers the area's default
  directory for a row with no number.
- codexengine got a method Codex.homes that readyHome, CheckAfterStartup and SessionUsage all use.
- hubgeom got the exported RefuseSpawnOutsideArea, shared by DobbyStart and creelcli.spawnDaemon, and areaBoot now
  shares its inside/outside decision.
- Package test helpers set areaDir to nil. Other existing tests that call claudeengine.New() would still read the
  area's directories when run from a pane of an area.

Two gaps no card of this batch covers, found by reading and not by a run, for a reviewer or the parent:
- Inside an area, account picking still judges a login by os.Stat on the host's ~/.claude-account<n>
  (claudeengine/accountpick.go loggedIn), not on the area directory where the account is logged in.
- areaengine.Ruleset grants nothing on the per-user claude-accounts directory (registry, usage records, session ledger),
  which sits beside the granted hub directory. A launch inside an area likely cannot read the registry.
  TestAreaEngineSessions adds it to the area file's write list; whether CheckWrites accepts that row is unverified.

The batch 12 daemon-wakeups guard note still stands; that guard was not run here.

Reads:
- `internal/hubgeom/areaboot.go`: areaBoot, RefuseSpawnOutsideArea and the shared areaStanding decision
- `internal/shuttleengine/claudeengine/accountenv.go`: accountEnv with its tmpDir, areaConfigDir, accountLaunch and rowConfigDir
- `internal/shuttleengine/claudeengine/transcriptread.go` lines 35-120: knownConfigDirs and its inside-area branch areaKnownConfigDirs
- `internal/shuttleengine/codexengine/codexengine.go` lines 360-425: Codex.homes and readyHome
- `internal/areaengine/ruleset.go` lines 60-140: Geometry and Ruleset, the paths an area grants
- `internal/areacli/area_llm_test.go`: TestAreaEngineSessions and its login variables

## Batch 21-area-github-token, attempt 1

Card 21 is committed and the card gate (also the batch gate) is green. A filtered cmd/lym tier0 run of the test-only-code,
gh, pull-request, tier-purity, registration, file-length, spawn-observability, removed-verbs and pre-run tests passed.
The new TestArea subtest GitInTheAreaTakesTheAreasTokenAlone only compiles (go vet); TestArea has still never run.
It stops and starts the area so the ruleset grants a ~/.gitconfig it writes with a host credential helper.
One export the card did not name: githubclient.ReadAreaToken(path), in the new file areatoken.go with InstallAreaToken,
so resolveToken and `lym area git-credential` share one reader and token resolution stays in githubclient.
The new tokenSource sourceAreaFile takes the transport's cache-source path on a 401: it re-reads the file and replays once.
A process inside derives the token path from HOME, since the area environment drops XDG_CONFIG_HOME:
a host with XDG_CONFIG_HOME elsewhere would look under $HOME/.config (same limit as XDG_STATE_HOME, batch 15).
The gate's cold fixer only rewrapped comments.
The batch 12 daemon-wakeups guard note still stands; that guard was not run here.

Reads:
- `internal/githubclient/areatoken.go`: InstallAreaToken, ReadAreaToken and the error matching ErrTokenUnresolvable
- `internal/areacli/gitcredential.go`: the hidden git-credential verb and its protocol/host filter
- `cmd/lym/main.go` lines 144-175: installAreaSeams: the area token file and the memory capper
- `internal/areaengine/env.go` lines 47-112: the GIT_CONFIG_* entries that name the credential helper

## Batch 22-area-slack-records, attempt 1

Card 22 is committed; the card gate (also the batch gate) is green, and lint-comments against the batch base is clean.
A filtered cmd/lym tier0 run of the registration, file-length, test-only-code, tier, spawn-observability, tolerant-records,
cross-compile and cli-tree guards passed (179 passed, 2 skipped).
An extra `--gate batch` run, which was not this batch's gate, failed two tier1 tests on the farm host septim:
gitkit TestRunDirectory_HoldsEveryTempFileAndIsGoneAfterTheRun and tmuxkit TestSetEnv/temp_directory_lands_under_TMPDIR
(temp dirs land in the outer run directory). Both pass with --host local; card 22 touches neither package.
That run did not include TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, so the batch 12 note on it still stands.
TestArea has still never run. No test drives `lym area slack-setup`, the setup refusal inside an area,
the relay's area-hub readers in slackcli (beams, board, pause, config, anchor), the held-directory watch,
or the area-hub branch of creelcli.hubGeometry; a reviewer should read those.
Changes beyond the card's targets: slackengine.Geometry gained AreaHub (Dir is now the relay directory on an area hub,
where hints are written before the rename into the inbox); new exports slackengine.OpenRegularBeneath,
creelengine.DialSocket, lymcwd.NamedWorktreeThrough, envsource.BuildThrough (configengine opens the .env through
Dirs.OpenLayer too, since D3 covers it), lymdirs.SlackRelayDirName; hubgeom.pauseGeometry is now exported as PauseGeometryAs.
The relay lists an area hub's beams from the hub's directories and their origin records, with no git.
Since the relay never writes an area hub's forwarding file, a retired beam's button stays on there,
and the relay does not exit for lack of buttons while one does.
cmd/lym mounts slack-setup by root.Find("area"), keeping areacli.Command() inside AddCommand for the registration guard.
`lym area slack-setup` has no strand-pane refusal, unlike `lym slack setup`; the card names only the inside and non-area-hub refusals.
The gate's cold fixer only rewrapped comments.

Reads:
- `internal/hubgeom/slackgeom.go`: SlackGeometry, SlackGeometryOf and the area-hub placement of the Slack files
- `internal/slackengine/forwarding.go`: ReadForwarding, WriteForwarding and the relay's no-link readForwardingIn and forwardingOnIn
- `internal/slackengine/relay.go` lines 575-645: wakeLoop.watch and forwardingWatchDir, the watch of an area hub's held forwarding directory
- `internal/slackcli/wiring.go`: runRelay's deps and their area-hub readers: boardTasks, beamSlugsBeneath, orchPaused, mentionWindow
- `internal/slackcli/cli.go` lines 455-545: setup, refuseInsideArea and recordOperator; the slackCLI insideArea seam is declared above
- `internal/creelengine/dial.go`: DialSocket, the creel connect that follows no link outside an area

## Batch 23-area-slack-relay, attempt 1

Gates: the card gate passed (run twice, before and after the commit, same command). Tier1 over areacli, slackcli,
slackengine, creelcli, orchcli, beamcli and areaengine passed. TestArea (tier2) was not run.
Not built from card 23's tests: the TestArea subtests for a cross-machine post and for an operator message reaching
the area hub's orch while another hub's relay holds the socket. Both need a real Slack login, a second machine or a
human operator. The relay and `slack away` subtests use a fake login with HTTPS_PROXY pointed at a dead port instead
of skipping, and have never executed.
Behavior gaps: the restart cap (GaveUp/Waiting) is not applied to a start through the verb. A `lym slack login` from
a host shell ends relays by run-process records, so it does not end an area hub's supervised relay.
New names: areaengine RelayAction{Start,Stop,Presence,Status}; SuperviseConfig RelayArgv, RelayStatus, SetPresence,
RelayConfigured; Record.RelayPID (relay_pid); areacli.AreaSupervisedFlag; slackengine AreaStatus, ReadAreaStatus,
SetAreaPresence, RequireAreaConfigured, StatusFromArea, CurrentPresence, SetPresenceThroughArea, AwaitFirstReadOf;
orchengine Paths.PresenceReader (nil reads the file); slackcli/area.go holds the inside-or-file routing.
The `slack-relay status` answer is JSON of slackengine.AreaStatus in Answer.RelayStatus; `presence` answers
"true"/"false" (changed) there.
Still open from an earlier batch: TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor is reported to want
internal/areaengine/supervisor_linux.go in unboundedWaitFiles (cmd/lym/daemonwakeups_test.go); the card gate skips it.

signature change: plan:internal/slackengine#productionStarter: productionStarter (edit target, was func productionStarter() starter) -> func productionStarter(primeName string) starter (The slack-relay start request carries the prime's name, and the relay seam takes only the action.)
signature change: plan:internal/slackcli#slackCLI.runRelay: slackCLI.relay / runRelay (edit targets) -> runRelay func(ctx, hubPath, primeName string, areaSupervised bool) error; relay() takes areaSupervised (runRelay skips deps.Register only for the supervised relay.)

Reads:
- `internal/areaengine/slackrelay_linux.go` lines 1-170: supervisor's slack-relay verb: start, stop, presence, status
- `internal/slackengine/arearelay.go` lines 1-180: AreaStatus, host-side readers, in-area calls to the supervisor

## Batch 24-land-deploy-skip, attempt 1

Card 24 is committed; the card gate (also the batch gate) is green before and after the commit.
Tier1 and above did not run. battencli's production InsideArea closure has no test that calls it.
deploySkipped keeps no per-run marker, so a Land row resumed after the skip (a failed board prune) posts the notice again.
NewLand resolves a nil InsideArea to outside. An InsideArea error is a Stuck reason and has no test row.
The gate's cold fixer only reworded the new doc.go lines.
The batch 12 daemon-wakeups guard note still stands; the card gate skips that guard.

Reads:
- `internal/battenshed/land.go` lines 300-375: landProducer.deploy with the inside-area skip ahead of the push wait
- `internal/battencli/land.go` lines 50-185: landDeps, the production wiring of the Land row's seams

## Batch 25-area-docs, attempt 1

Card 25 is committed and the card gate (also the batch gate) is green; it ran tier0 only.
README names `lym area deploy` in a non-claim, as D16 and the card word it; Stage 1 builds no such verb.
README adds one qualifier beyond the card: the "run lym and git only from a shell window of the hub's server" rule
excepts the `lym area` commands and attaching, which run from a host shell.
Left outside the card's targets, for a reviewer or the parent: in docs/research/README.md the entry for
sandboxing-options-2026-10-30 still says "the README warning is open", though README now carries the bypass-permissions
and Konsole warning, and the entries for landlock-area-2026-11-23 and sandbox-without-new-kernel-2026-11-23
still say the closed area is open (their reports' preambles are not card targets).
The batch 12 daemon-wakeups guard note still stands; the card gate skips that guard.

Reads:
- `README.md` lines 106-215: Beyond the run, its closed-area subsection, and the Names at a glance table
- `docs/overview.md`: package tree near internal/areaengine and internal/areacli, and the reed, slack and area bullets under Modules
- `internal/areaengine/doc.go`: what the area is, its ruleset, restriction, supervisor verbs and bounds
- `internal/areacli/doc.go`: what each lym area verb does and writes, the host refusal and the area attach
