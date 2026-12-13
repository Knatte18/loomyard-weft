```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff changes with a concrete input, including the failure paths, and found two problems.

**Functions and branches traced**

| Function or branch | Case traced | Result |
|---|---|---|
| `beneath.Open` / `beneath.Dial` (Linux) | Root is a link; `rel` is `../x`; a socket link; a plain socket | Correct. Same bytes as the base `areaengine.OpenBeneath` / `DialBeneath`; only the error prefix changed. |
| `beneath` (other platforms) | Any call | Correct: `ErrUnsupported`. `DialSocket` never reaches it off Linux. |
| `creelengine.DialSocket` | Linux; directory a link; socket missing | Correct. Takes the path the base took outside an area. |
| `creelengine.resolve` / `serveBroker` without `refuseOtherArea` | Peer whose `/proc` entry cannot be read, on a kernel with no pidfd | Wrong: finding 2. |
| Outbound `attempt` with `Startable` removed | Not capped, then capped | Correct. |
| `creelcli` `hubDirectory.Record`, `Geometry`, `RepositoryName`, `hubGeometry` | Registry unreadable; hub not recorded | Correct; same as the base path outside an area. |
| `creelcli.spawnDaemon` | Inside a tent; outside one | Correct. |
| `creelcli` `SendReady` / `RelayPostReady` | Not configured; relay lock unreadable | Correct. |
| `hubregistry.Record`, `Live`, `Find`, `Lookup` | Kept entry gone; Bolt shortname missing; legacy record | Correct. The base dropped `off &amp;&amp; gone`, and `off` was always true outside an area. |
| `machinecli` `hubsToSweep` / `lookupHub` / `startHub` | cwd hub already listed; `recordDir` error | Correct. |
| `configreg.PrepareRunSettings` | `area` set to an object; `area` set to a scalar; an unknown module | Correct. The scalar is dropped too, and an unknown module is still refused. |
| `stopclass`: `ActionDeploy` removed | Stored `beam.autonomy_cells` entry `deploy@full` | Wrong: finding 1. |
| `slackengine.AwaitFirstRead` | State missing; relay gone; refusal recorded; timeout | Correct; equal to the base `firstReadStatus` path. |
| `slackengine` `EnsureRelay`, `EnsureRelayWhileAway`, `StopRelay`, `productionStarter` | Not configured; buttons off; relay live | Correct. |
| `slackengine` `readForwardingIn`, `forwardingOnIn`, `retire` `dropForwarding`, `wakeLoop.watch` | Forwarding file missing; directory missing | Correct. |
| `hubgeom` `SlackGeometry` / `SlackGeometryOf` / `CreelGeometry` | No shortname record; machine name unreadable | Correct. |
| `hubgeom` `ReedGeometry`, `DobbyStart` spawn | Prime worktree; inside a tent | Correct. |
| `slackcli` `barLine`, `status`, `away`, `relay`, `runRelay`, `orchPaused`, `receiverPaused`, `beamSlugs`, `openKnockOffs`, `mentionWindow`, `orchProject` | Machine paths error; presence error; pause record missing; beam slug | Correct; the base non-area branches. |
| `reedcli` pre-run skip (`"reed"`), attach, window, watchdog | Group verb; attach in a worktree | Correct. The base `HostAttachCommand` was `"reed"`. |
| `reedengine` `shellOptionArgvs`, `serverSpawnArgv`, selvage split, `ensureServerAndSessionLocked`, identity source | `BootArea` nil case | Correct; matches the base outside an area. |
| `proc` `capProcessMemoryPlatform` / `startScopeArgs` | Limit 0; limit above 0 | Correct. Delegate stays true and no CPU weight is set, as the base passed `(0, true)`. |
| `proc` `runMemoryCappedPlatform` / `runScopedPlatform`; `limitDataSegment` move | No capper | Correct. |
| `githubclient` `resolveToken`, `OldPlaceTokenFiles`, `migrateCredentials`, `oldPlaceTokenNames` | Unlistable old place; link at the token name | Correct. |
| `shuttleengine` `tentCredentials.paths` / `refusal` | No gh hosts file | Correct. |
| `claudeengine` `accountLaunch`, `registeredAccounts`, `rowConfigDir`, `loginStep`, `knownConfigDirs`, `recordedHubAccountDirs`, `defaultTentAccount`, `UserSetupSource.resolveConfigDir`, `OpenLaunch` | Account on the default directory; no hub record | Correct. |
| `codexengine` `readyHome`, `CheckAfterStartup`, `SessionUsage` through `resolveHomes` | Normal case | Correct. |
| `battenshed.deploy` | Branch in `landing.deploy_branches` | Correct. |
| `hibernatecli`, `idecli`, `lymcwd.resolveCore`, `cliwire.ResolveStandalone`, `runpusher.start`, `tendercli` push seams, `loomcli` peers, `gatecli` farm refusals, `orchengine.WithPresence`, `lymtemp.resolveRootPath`, `shortcutcli.newShortcutCmd` | Normal path plus one boundary each, such as a run directory under a leftover `lyma-` root, or a shortcut with one argv | Correct. |
| `cmd/lym` `PersistentPreRunE` and `notifyExitAndSweep` | cwd unreadable; normal case | Correct. |

**Findings**

1. MEDIUM, class `design`, at `internal/stopclass/actions.go:85`, where the `ActionDeploy` const and its table row were removed.
   - A hub or beam config that holds a `beam.autonomy_cells` override for the deploy row, such as `deploy@full: operator`, now fails to load.
   - The cause: `stopclass.ParseCell` refuses an action the table has no row for. `dobbyengine.checkAutonomyCell` then turns that into `configengine.MarkInvalid` ("names no cell").
   - At the base this override was legal: the row had no `noOverride` and its `full` cell was the orch's.
   - No reinterpretation or drop ships for it, unlike the `removedModules` drop for `area` run settings.
   - Evidence: `internal/stopclass/cells.go:28-40`, `internal/dobbyengine/autonomycells.go:156-161`, and the base row in the `stopclass` diff piece (`ActionDeploy`, `off: VerdictOperator … full: VerdictOrch`, no `noOverride`).

2. LOW, class `design`, at `internal/creelengine/server.go:339-367`, where `refuseOtherArea` was removed from `resolve` and `serveBroker`.
   - At the base, the production daemon always set `OtherArea`, inside an area or not. Evidence: the removed `daemonOptions` line, `OtherArea: func(pid int) (bool, error) { return areaengine.HostProc().InsideOtherArea(pid, hubKey) }`, in the `creelcli` diff piece.
   - `InsideOtherArea` returned an error for a peer whose `/proc` entry could not be read, so every verb but deliver and confirm was refused for it.
   - Now only the pidfd poll stands in, and `creelengine` `doc.go` says the poll is skipped on a kernel that hands out no pidfd.
   - On such a kernel, a peer that has exited or cannot be read is served every verb, and its sender is resolved from a failed ancestry walk.
   - The rewritten doc line claims the old guarantee still holds: "A peer whose process cannot be read or exited before the daemon read it is served deliver and confirm alone" (`internal/creelengine/doc.go`, `# Peers` section, from the diff).
   - The test that pinned the base behaviour, `APeerWhoseProcessCannotBeReadIsRefused`, was deleted.

**Tool calls**

1. Showed the base `areaengine` `OpenBeneath` / `DialBeneath`, `creelengine/server.go` lines 336–368, `configreg/runsettings.go` `PrepareRunSettings`, and grepped `stopclass` for its action lookups. My context had none of these code bodies.
2. Read `stopclass/cells.go` `ParseCell`, found its callers, and grepped the base templates for "deploy". This was to see how a stored override naming the removed action is handled.
3. Read `dobbyengine/autonomycells.go` `checkAutonomyCell`, the one caller of `ParseCell`, to confirm the refusal path.

I created no throwaway repositories.
