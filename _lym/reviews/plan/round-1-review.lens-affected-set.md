```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I list what reads or asserts it and which cards cover that. Throwaway repositories created: none.

**Per change: the affected set and the cards that cover it**

1. Card 1: `lymtemp.resolveRootPath` accepts an area root, so `ProcessRoot` answers it inside an area.
   - Readers: `ProcessRoot` callers, including `creelcli.hubGeometry` (its inside branch uses only the registry, so it is unaffected); claudeengine's `CLAUDE_CODE_TMPDIR`; the `TestResolveRootPath` and `TestOpenRoot` rows; the `PATTERN-lym-files` Temp root background.
   - Covered by cards 1 and 19.
2. Card 2: `AreaDirName`, the area file type, the state, token and hub-area directory names, and `Proc.IsAreaHub`.
   - Readers: the doc's bound sentence (card 2) and the later cards that use them.
   - Covered.
3. Card 6: moves `stripTraceID` and `stripIdentityEnv` to `spawnenv.go` and adds `StripSpawnIdentity`.
   - Readers: `ensureServerAndSessionLocked` (card 6), and `lifecycle_test.go:275` and `:288`. Those tests stay in the same package, so they still compile.
   - The ratchet entry `cmd/lym/filelength_test.go:57` is lowered by cards 6 and 14.
   - Covered.
4. Card 14: moves `serverSpawnArgv` to `spawnargv.go` and adds `BootArea`.
   - Readers: the spawn closure, the test at `lifecycle_test.go:194` (same package, holds), the ratchet (card 14), and `hubgeom.ReedGeometry` (card 14).
   - Covered.
5. Card 9: `proc`'s area branch.
   - Readers: `CapProcessMemory` (reed's pane cap), and `RunMemoryCapped` and `RunScopedVia` (`gaterun.RunTiedChild`, `testcover`).
   - Callers are unchanged. Covered.
6. Card 17: `lymcwd.resolveCore` guard, `RootCheck`, and the `Live`/`Record` narrowing.
   - Readers include the `Records.Live` callers: `machinecli/hubs.go:35`, `slackcli/wiring.go:161`, and `claudeengine/machineusage.go:126`. The machineusage walk reads `fabriclayout.ClaudeAccountsDir` of every live hub, area hubs included.
   - Card 17 does not cover machineusage's walk. That is the handler's repository-wide item, so I do not repeat it below.
7. Card 22: Slack geometry for an area hub (setup, maps, relay files moved to the area state directory).
   - Readers: `SlackGeometryOf` and `SlackGeometry` users (the relay, `liveHubGeometries`, slackcli, creelcli's slack bridge, beamcli dobbydeps).
   - Path derivations outside the geometry: `orchcli/paths.go:29` copies only `PresencePath`, which is unchanged.
   - Covered.
8. Card 22: forwarding read through `forwardingOnIn` on the relay side.
   - The card names `inbound.handle`, `channelKeeper.ensure`, `bridgeSender.sendOne` and `bridgeReader.handleEnvelope`.
   - Relay-side readers it misses: `relay.go:381`, `:631`, `:676`, `:695` and the watch at `:590`; `outbound.go:188`; `bridgein.go:892`; `keeper.go:438`; the write `dropForwarding` at `keeper.go:487`.
   - Partly covered (Finding 1).
9. Card 22: host creel dials through `DialBeneath` (`Client.connect`, `socketAnswers`).
   - Other host dials of creel sockets: `creelcli/hubsverb.go:40`, a raw `net.Dial("unix", socketPath)`.
   - Partly covered (Finding 2).
10. Card 23: an in-area reader of relay state, presence or tokens asks the `slack-relay` verb.
    - The card covers `away`, `status`, `SendReady` and `starter.ensure`/`StopRelay`. The `EnsureRelay` callers in fabriccli/anchordeps, orchcli/start, slackcli/wiring and beamcli/dobbydeps are covered through `ensure`.
    - Missed in-area readers and writers of credential-directory or relay files:
      - `creelcli/slackbridge.go:127` (`RelayPostReady`: `RelayLive`) and `:87`/`:119`;
      - `slackcli/cli.go:549` (`start`: `RequireConfigured` reads the token file) and `:675` (`setPresence`, used by `back`);
      - `slackcli/hook.go:132`, `:155`, `:169` (turn-end hooks: `ReadPresence`/`WritePresence`);
      - `slackcli/toggle.go:71`, `:173` (`ReadPresence`) and `:211` (`RequireConfigured`);
      - `beamcli/dobbydeps.go:1080` (dobby `ReadPresence`);
      - `orchengine/prompt.go:41` (orch pointer `ReadPresence`; it degrades to a Debug log).
    - Partly covered (Finding 3).
11. Card 23: the relay registers no `runproc` record when `--area-supervised` is set.
    - Readers of that record: `StopRelay` (`slackengine/start.go:147`), the `EndSubject` spare list (`runproc/end.go:110`), and the `PATTERN-child-processes` background (card 26).
    - Covered.
12. Card 24: `LandDeps.InsideArea`.
    - Readers: `battencli.landDeps` and `envkit` `nilLegal`, plus the reflective tests in the card's `Uses`.
    - Covered.
13. Cards 19 and 20: engine config directories.
    - Readers: `accountLaunch` (and through it `rowConfigDir` and `launchConfigDir`), `knownConfigDirs`, `resolveConfigDir`, `readyHome` and `prepareHome`.
    - Covered.
14. Card 21: `resolveToken`'s area branch. It is the only token resolver. Covered.
15. Card 15: `installAreaSeams` in the root pre-run. The reader is `TestPersistentPreRunE_InstallsSeams`. Covered.

**Findings**

1. **MEDIUM**, class consistency, `_lym/plan/22-area-slack-records.md` (the Intent's "every relay-side reader").
   - Summary: the card routes four `ForwardingOn` sites through the symlink-safe `forwardingOnIn` and leaves the relay's other reads and its write of the agent-written forwarding file on plain path opens, against D3's symlink rule.
   - Missed readers: `relay.go:381`, `:631`, `:676`, `:695`; the watch at `relay.go:590`; `outbound.go:188`; `bridgein.go:892`; `keeper.go:438`. Missed write: `dropForwarding`, called at `keeper.go:487`.
   - Evidence: the `ReadForwarding`/`ForwardingPath` grep across `internal/slackengine`.
2. **MEDIUM**, class consistency, `_lym/plan/22-area-slack-records.md` (the creel dial paragraph).
   - Summary: host-side dials of creel sockets go through `DialBeneath` only in `Client.connect` and `socketAnswers`, while `creelcli/hubsverb.go:40` still dials a creel socket path with a raw `net.Dial`.
   - Evidence: `creelcli/hubsverb.go:40`.
3. **HIGH**, class consistency, `_lym/plan/23-area-slack-relay.md` (the "Inside an area" paragraph).
   - Summary: D12 says every in-area reader of relay state, presence or tokens asks the verb. The card converts only `away`, `status`, `SendReady` and `ensure`/`StopRelay`, so the other in-area sites still read or write files in lym's credential directory or the relay directory, which the area cannot reach.
   - Missed sites:
     - `creelcli/slackbridge.go:127` (`RelayPostReady`: `RelayLive`) and `:87` (`RequireConfigured`);
     - `slackcli/cli.go:549` (`lym slack start`: `RequireConfigured`) and `:675` (`setPresence`, used by `lym slack back`);
     - `slackcli/hook.go:132`, `:155`, `:169` (turn-end hooks: presence read and write);
     - `slackcli/toggle.go:71`, `:173`, `:211` (presence reads and `RequireConfigured`);
     - `beamcli/dobbydeps.go:1080` (dobby presence read);
     - `orchengine/prompt.go:41` (orch pointer presence read; it degrades silently).
   - These fail or silently lose state inside an area.
   - Evidence: the slackengine reader grep listed above.

Tool calls:
1. Grep for slackengine relay-state, presence and credential readers, `StopRelay`/`EnsureRelay` callers, and users of the moved reed helpers. The manifest read only `SendReady` and the relay starter, not every in-area reader.
2. Grep for `RoleSlackRelay` users and Slack path derivations outside `slackgeom.go`, plus `slackcli/cli.go:540–552` and `:660–678`. I needed to identify the `start` and `setPresence` verbs, which the manifest did not cover.
3. Grep for unix dials in the creel and slack packages, and the function list of `hook.go`/`toggle.go`. The manifest read only `Client.connect` and `socketAnswers`, and did not show which verbs those files hold.
