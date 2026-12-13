```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each signature, key, output and behaviour the diff changes, I checked every caller, test, doc, stencil and rule document that reads or describes it.

## List: per change, the affected set and whether it is covered

- **`creelengine.HubDirectory` lost `Startable` (`hubs.go`).** Callers: `creelcli/hubdirectory.go`, covered. `outbound.go` attempt, covered. `outbound_test` row, removed and covered. The test fake `internal/testkit/creelfake/hubs.go` still has `Startable` and `SetUnstartable`: **not covered** (F1).
- **`creelengine.Options.OtherArea` and `refuseOtherArea` removed.** `creelcli/daemon.go` daemonOptions, covered. `daemon_test`, covered. The `server_test` rig field and rows, covered. `creelengine/doc.go`, covered. The `PATTERN-strand-broker` background, covered. `docs/overview.md` creel paragraph, covered.
- **`creelengine.DialSocket` moved to `beneath.Dial`.** `dial.go`, covered. `creelengine/doc.go`, covered. `creelcli/doc.go` line "every client connect to a socket through creelengine.DialSocket", still true, covered.
- **`hubgeom` refusals** (`RefuseSpawnOutsideArea`, `RefuseHubDaemonFromSession` and `NarrowedSession` replaced by `RefuseHubDaemonInTent`).
  - Callers covered: `creelcli/spawn.go`, `dobbygeom.go`, `gatecli` farm, farmssh and pair, `runpusher`, `tendercli`, `loomcli/peers`.
  - Tests covered: the new `hubdaemontent_test`.
  - Docs covered: `hubgeom/doc.go`, `gatecli/farmdoc.go`.
  - Rules covered: the `PATTERN-closed-area` background deleted, `tmuxkit` env clear updated. No stale reference anywhere (grep).
- **`hubgeom.CreelGeometryAt` and `SlackGeometryOf` signatures.** Callers `creelcli/hubdirectory.go` and `slackcli/wiring.go` covered. `hubgeom_test` covered.
- **`hubregistry` (`Records.Inside`, `AreaOff`, `RecordArea`, `AreaHubs`, `IsAreaHub`, `Entry.Area` removed).**
  - Callers covered: `creelcli`, `machinecli`, `slackcli`, `claudeengine/machineusage.go`.
  - Tests covered: `hubregistry_test`, `creelcli` tests, `machinecli` start and sweep tests, `slackcli` geometry test.
  - Docs covered: `hubregistry/doc.go`, the overview line, the `PATTERN-lym-files` hub directory line, the `PATTERN-agent-addressing` across-hubs rule.
- **`slackengine` API** (`EnsureRelay` and `EnsureRelayWhileAway` arity, `CurrentPresence` and `AreaStatus` removed, `Geometry.AreaHub` removed).
  - Callers covered: `beamcli/dobbydeps`, `fabriccli/anchordeps`, `orchcli/start`, `slackcli/wiring`, `orchcli/paths`, `orchengine/prompt` and `state`.
  - Tests covered: `relay_test`, `files_test`, `hubgeom_test`.
  - Docs covered: `slackengine/doc.go`, `slackcli/doc.go`, `fabriccli/doc.go`, `orchengine/doc.go`, the overview slack paragraph.
- **`fabriccli.InstallHubDaemonStarter` removed.** `cmd/lym/main.go` covered. `fabriccli/doc.go` covered.
- **`lymcwd.InstallHubGuard` and `cliwire.InstallToldDirGuard` removed.** `main.go` covered. `prerunseams_test` want-list covered. Docs: no remaining mentions.
- **`shortcutcli.Mount` signature.** `main.go` covered. `shortcuts_test` in `cmd/lym` covered. `shortcut_test` covered. `shortcutcli/doc.go` covered.
- **`configreg.Module.WriteNotice` and the area module removed.**
  - Covered: `configcli/hubwide.go`, `configreg_test` hub-wide list, `configstrictness_test`.
  - Covered: the `PATTERN-config-layers` degrading list, the overview config section.
  - `removedModules` has a row in `runsettings_test`, covered.
- **`stopclass.ActionDeploy` removed.** `stopclass_test` row covered. Overview settlement table covered. `contracts/orchrole` had no deploy text at the base either (git grep), covered.
- **`battenshed.LandDeps` `InsideArea` and `RecordAreaDeploy` removed.** Covered: `battencli/land.go`, `land_test`, `envkit` nil-legal and `FullEnv`, `loomcli` wiring_seams_test (commit 92cefb2f4), `battenshed/doc.go`.
- **Removed from the reed packages:**
  - `reedengine.Geometry.BootArea`, `AreaShellRCEnv` and the `shellOptionArgvs` arity.
  - The `reedcli` attach host form and the `areacli.HostAttachVerb` and `HostAttachCommand` constants.

  Callers covered: `hubgeom.ReedGeometry`, the `serverconfig_integration_test`, `attach_test` and `windowsize_test`. The pre-run skip list is restored to "reed", which matches the base value `HostAttachCommand = "reed"`. `tented.go` covered.

  Docs covered: `reedengine/doc.go`, `reedcli/doc.go`, the attach Long text, the `PATTERN-cli-cobra` stdio exemption.
- **`proc` scope API removed** (`CapScope`, `StartScope`, `StopScope`, `UnitsWithPrefix`, `InstallAreaCapper`, exported `LowCPUWeight`). `proc/doc.go` covered. `export_linux_test` and `processscope_parse` test covered. No external callers remain (grep).
- **`githubclient` area token removed.**
  - Covered: `credentialdir.go` and its tests, `githubclient_test`.
  - Covered: `shuttleengine/tentcredentials.go` and its test, `lymdirs` constants.
  - Covered: `githubclient/doc.go`, the `PATTERN-tent-exits` credentials rule.
- **`claudeengine` and `codexengine` area dirs removed.** Engine tests and docs updated, covered.
- **`lymtemp` area root removed.** `root.go`, `root_test` and `doc.go` covered. The `PATTERN-lym-files` temp section covered.
- **`termwindow.KonsoleSeparateArguments` removed.** Its test is covered.
- **`internal/testkit/prockit` removed.** No remaining importers or mentions (grep).
- **`orch-template-exit-relaunch.md` stencil.** Its render is described in `orchcli/doc.go`, which now drops how the whole hub is ended: **partly not covered** (F2).
- **PATTERN.md and the rule backgrounds.** The `PATTERN-closed-area` entry was removed. The `PATTERN-child-processes` rule text was updated, and its background's last line matches. The `daemon-wakeups` list was updated with `daemonwakeups_test`. No reference to `PATTERN-closed-area` remains (grep).
  - The `PATTERN-child-processes` background still names `runproc.EndListed` as an end verb. The function exists, but its only production caller was the deleted area. That leftover is for the handler; the rule text still matches the code.
- **The directive declares no PATTERN changes**, so the "Declared PATTERN changes landed" check has nothing to check.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. The 92cefb2f4 message ("restore the reed group's pre-run skip") matches its diff and the base constant value.

## Findings

**F1**
- Severity: LOW
- Class: consistency
- Location: `internal/testkit/creelfake/hubs.go:179-190`
- Summary: The fake still implements `Startable` and `SetUnstartable` for a `creelengine.HubDirectory` method the diff removed. Nothing calls either one now: the only test that used them went with the removed row in `outbound_test`. That leaves dead test support for a concept that no longer exists.
- Evidence: the `hubs.go` diff removes `Startable` from the interface. My grep shows `creelfake/hubs.go:179`, `:186` and `:187` still defining both.

**F2**
- Severity: LOW
- Class: consistency
- Location: `internal/orchcli/doc.go:82`
- Summary: The doc now says only that the beam's stop button ends a beam. The stencil it describes still tells the operator that "the stop button on the prime's status bar ends the whole hub". The doc drops that half instead of replacing `lym area stop` with it, so it under-describes what the relaunch prompt says.
- Evidence: the `orchcli/doc.go` hunk (diff piece 046, lines 9-11) against `contracts/stencils/orch/orch-template-exit-relaunch.md:5` in its new text (diff piece 003, line 10).

## Tool calls
1. A repo-wide grep for references to the changed and removed symbols, to find stale callers and docs the manifest lacked. It was noisy because "beneath" is a common word.
2. A narrowed re-grep of the same symbol set, plus the overview's package-tree lines, to find stale references and see whether the overview lists packages exhaustively.
3. A check of whether `docs/overview.md`'s package tree is exhaustive (it is not), and of the base's area lines in it. This settled whether the new `internal/beneath` needs an overview entry: it does not.
4. `git grep` for deploy text in `contracts/orchrole` at the base, and the callers of `PrepareRunSettings` and `Lookup`. This covered the affected set of `ActionDeploy` and the run-settings drop.
5. A grep for how `configreg` and the profile packages refuse unregistered modules. This was to check the commit message's claim about leftover run settings. The result was inconclusive, so I raised no finding.

I created no throwaway repositories.
