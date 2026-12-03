```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens on the 26-card area plan. I found five defects, one of them BLOCKING. The import graph has no cycle, and the glyphs the cards list all resolve, three of them as ambiguous (finding 2).

**1. BLOCKING — Card 22 (D3, D12): the relay still follows a link in the forwarding file at two read sites.**
D3 says every relay read of the agent-written forwarding file goes through `OpenBeneath`. Card 22 moves only `internal/slackengine#inbound.handle` (inbound.go:700) and `internal/slackengine#channelKeeper.ensure` (keeper.go:105) to `forwardingOnIn`. Two other relay paths still call `ForwardingOn(…ForwardingPath…)`, which follows links:
- `internal/slackengine#bridgeSender.sendOne`, at `internal/slackengine/bridgeout.go:203`
- `internal/slackengine#bridgeReader.handleEnvelope`, at `internal/slackengine/bridgein.go:335`

Fix: add both glyphs to card 22's `**Edit:**` and route them through `forwardingOnIn`.

**2. LOW — Card 9: three of its Edit glyphs resolve as ambiguous.**
`lym quarry resolve` answers `ambiguous` for `internal/proc#capProcessMemoryPlatform`, `internal/proc#runMemoryCappedPlatform` and `internal/proc#runScopedPlatform`. Each is declared in both a `_linux.go` and a `_windows.go` file.
- If the gate's resolve pass treats them the same way, card 9 gets `glyph-ambiguous`.
- The card also never says whether the Windows declarations change. Its Intent says they stay unchanged with no capper; it should say so, or name the Linux files.

**3. LOW — Cards 15 and 17: the guard test that pins the pre-run's seam installs doesn't list the two new seams.**
`cmd/lym#TestPersistentPreRunE_InstallsSeams` parses the pre-run in main.go and pins each seam it installs:
- `fabricengine.InstallWorktreeSeam`
- `fabricengine.InstallPairFolderNamer`
- `fabricengine.SetWorkspaceBuilder`
- `shuttleengine.InstallPassageReader`
- `fabriccli.InstallRequiredSeams`

Card 15 adds `installAreaCapper`, which calls `proc.InstallAreaCapper`, and card 17 adds `lymcwd.InstallHubGuard` to the same pre-run. Neither card puts the test under `**Edit:**` to add them, so removing either install later fails no test.

**4. LOW — Cards 16, 17, 22 and 23: they make the CLI module background false without editing it.**
`pattern/PATTERN-cli-cobra.md:56-70` says `<module>cli` imports `<module>engine` and lists every deviation. Its `machinecli` line names its imports exactly. The cards add these imports with no card editing that background:
- `reedcli` (card 16), `creelcli`, `slackcli` and `machinecli` (card 17) and `slackcli` again (card 23) import `areacli`.
- `areacli` itself imports `areaengine`, `hubregistry`, `hubgeom`, `reedengine`, `lymtemp`, `proc`, `runproc` and `shuttleengines`.
- `cmd/lym` mounts `slackcli`'s `AreaSlackSetupCmd` under `lym area`.

Fix: add `//pattern/PATTERN-cli-cobra.md` under `**Extends:**` on card 17 (or 26), with those deviations.

**5. LOW — Card 25: the overview's slack bullet goes stale.**
The slack bullet in `docs/overview.md` (`## Modules`, around line 1020) says the relay "starts through a double fork, so no pane's tree holds it, and its files sit in the hub's `.lym/slack/` directory". Cards 22 and 23 change both for an area hub: the files move to `<area state dir>/slack/` and `relay/`, and the supervisor starts the relay. Card 25 adds only an **area** bullet. It should also edit the slack bullet, and the reed bullet's attach description (changed by card 16).

**Tool calls beyond my context:**
1. `go list -deps` for reedengine and areaengine: checked that the new imports into areaengine (from githubclient, slackengine, claudeengine, battenshed and hubgeom) form no cycle.
2. `lym quarry resolve` over every existing glyph the cards list: confirmed the spellings resolve.
3. The same resolve, printed one status per glyph: to see which answered ambiguous.
4. Greps for the callers of changed members (`ForwardingOn`, `SlackGeometry`, `EnsureRelay`, `serverSpawnArgv`, the env strippers, `LandDeps`, `resolveToken`, `knownConfigDirs`), the `LYM_*` names and the CLI import rule: callers outside the pre-read.
5. Read `TestPersistentPreRunE_InstallsSeams`, the CLI module background's deviations list and the enclosing functions at bridgeout.go:203 and bridgein.go:335: findings 1, 3 and 4.
6. `go list -deps` for shuttleengines, hubgeom, hubregistry, reedengine, lymtemp, runproc and proc, plus `TestRootHookSuppressedUnderTest`: checked that areacli's imports form no cycle with the cli packages that import it, and what the root hook test asserts.
