```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the review range to the Goal points of the decision record.

**Decisions.** The record holds no `Added after Discussion` entries, so the decisions are the Goal points:
- G1: delete `internal/areacli`, `internal/areaengine` and the `lym area` verb.
- G2: every importer keeps working. A helper still needed moves under a name that does not say area, and code paths that exist only for a process inside an area go.
- G3: remove the `area` config module, its keys, the per-machine area file and the grant list, with their loading and registration.
- G4: remove `docs/area-contract.md`, the README paragraph, and every live-feature mention in `docs/`, `PATTERN.md`, the pattern backgrounds, skills and stencils. Research reports stay as dated records.
- G5: `shuttle.tenting` and `lym tenter` are unchanged.
- Done-when: no Go package, verb, config key, skill or doc page names the area as something lym has.

**Per change**
- C1: deletion of `internal/areacli` and `internal/areaengine` (diff pieces 007–021, 86 files, deletions only) → G1.
- C2: `cmd/lym/main.go` → G1/G2. It drops `installAreaSeams`, `checkAreaHub`, the exempt-verb helpers, the area mount, `AreaSlackSetupCmd` and the `shortcutRunsArgv` predicate. `areahubrefusal_integration_test.go` is deleted. Forced by C2: the `prerunseams_test`, `shortcuts_test`, `sandbox_coverage_test`, `configstrictness_test` and `daemonwakeups_test` edits.
- C3: the new `internal/beneath` package (`Open`, `Dial`, Linux and other-platform variants, test) and `creelengine.DialSocket` moved onto it → G2, the helper move.
- C4: `hubgeom` → G2. `areaboot.go` and `RefuseSpawnOutsideArea` are deleted, `RefuseHubDaemonInTent` moves to `hubdaemontent.go` with its test, `CreelGeometryAt` is inlined, and `slackgeom` loses its area branch. Forced by C4: the call sites in `creelcli/spawn.go`, `dobbygeom.go` and `gatecli` (`farm.go`, `farmssh.go`, `pair.go`).
- C5: removal of the area branches → G2, in:
  - creel: `creelcli` (hubdirectory, daemon, slackbridge, cli guard) and `creelengine` (`OtherArea`, `Startable`, `refuseOtherArea`, docs, tests);
  - slack: `slackcli` and `slackengine` (`AreaStatus`, `AreaHub`, the start through the area, `watchdir`);
  - reed: `reedcli` (`areaattach.go`, attach host form, window, watchdog) and `reedengine` (`BootArea`, rc-file shell);
  - `hubregistry`: area registry, `Inside`, `AreaOff`;
  - `machinecli`: area-hub skip and refusal;
  - `githubclient`: area token;
  - `proc`: `AreaCapper`, `CapScope`, `StartScope`, `StopScope`, `UnitsWithPrefix`;
  - `lymtemp`: area root;
  - `claudeengine` and `codexengine`: area config dirs, state home, onboarding seed;
  - `hibernatecli` and `idecli`;
  - `battenshed` and `battencli`: area deploy record;
  - the narrowed-session checks in `runpusher`, `tendercli`, `loomcli` and `gatecli`;
  - `lymcwd` `InstallHubGuard`, `cliwire` told-dir guard, `fabriccli` `InstallHubDaemonStarter`;
  - the `orchcli` and `orchengine` `PresenceReader`;
  - `termwindow` `KonsoleSeparateArguments`;
  - `beamcli`: `BeamStartFromHost`, relay start.
- C6: `configreg` → G3. The area module row and its `configreg_test` flag are removed, and `removedModules` drops leftover `area` run settings, which G2 forces for existing hubs. The config verb's `lym config area` branch in `configcli` goes too.
- C7: `stopclass` → forced by C1/C5. `ActionDeploy` was taken only by `lym area deploy`. The `configreg.WriteNotice` field and its `configcli` report go with the area switch. The overview table row goes with them.
- C8: docs, README, glossary, PATTERN entry and backgrounds, orch exit stencil, package `doc.go` texts, the `standalonestate` and `tmuxkit` comments → G4.
- C9: research preambles and index entries (commit 84a4a936d) → G4. `PATTERN-research-preamble` forces them, since the change acts on those studies.
- C10: removal of `testkit/prockit`, the `envkit` nil-legal and `FullEnv` rows, and `tmuxkit` `areaNarrowedEnv` → forced by C1/C5.
- C11: `filelength_test` ratchet lowered → forced by the shrunk files.
- C12: `githubclient` `credentialdir_test` gains a stale old-place row → forced. It replaces the "older is removed" coverage the deleted area-token row held.
- C13: commits 92cefb2f4 and 2deba5a46 (reed pre-run skip restored to "reed", `wiring_seams` entry, format) → forced by C5.
- C14: `slackcli/records.go` `relayReading`, which replaces `AreaStatus` → forced by C5.

**Per decision**
- G1: C1, C2.
- G2: C3, C4, C5, C7, C10, C13, C14. Partly unbuilt: see F1.
- G3: C6. The per-machine area file loading and the grant list go with C1.
- G4: C8, C9.
- G5: no change needed. The tent edits in `tentcredentials`, `tentaccount` and `reedcli/tented` only drop area branches.
- Done-when: C1–C9, except the leftovers in F1.

**Findings**

F1. MEDIUM, class `scope`. Several code paths and seams that existed only for the area survive with no remaining production user, so G2 ("code paths that exist only for a process inside an area… go with it") is not fully built:
- `configengine.Dirs.OpenLayer` and `envsource.BuildThrough`. Both were added by area commit b0f0b3fdc. Their only setters at the base were `internal/areaengine/config.go:85` and `internal/slackcli/wiring.go:545`, and both setters are gone.
- `lymcwd.NamedWorktreeThrough` (`internal/lymcwd/lymcwd.go:105`). It came in with b0f0b3fdc, and its only non-default reader was the removed `slackcli` `readBeneath`.
- `shuttleengines.HostInstalls`, plus `claudeengine.HostInstall`, `codexengine.HostInstall` and the `shuttleengine.HostInstall` type. The only base caller was `internal/areacli/geometry.go:89`.
- `standalonestate.UserStateHome`. The only base production caller was `internal/areacli/inside.go:133`, and today only its test calls it.
- `runproc.EndListed` and `DecodeRecord`. The only base callers were `internal/areacli/stop.go:136` and `:208`, and `pattern/PATTERN-child-processes.md` still describes `EndListed`.
- `testkit/creelfake` `Hubs.Startable` and `SetUnstartable` (`internal/testkit/creelfake/hubs.go:179-190`). They stand in for the `HubDirectory.Startable` method the diff removed from the interface.

Fix: delete each of these with its tests and doc lines, or name the surviving caller that justifies keeping it.

No unrequested-scope finding: every other change traces to a Goal point or is forced by one.

Tool calls: none. Throwaway repositories: none created.
