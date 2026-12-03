---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Carried the proposed Edit, Extends and Intent changes, and also had `status` answer the machine's presence, since the proposal sends presence reads to `status`, whose answer held no presence. Self-check: `lym slack login`, a `ReadCredentials` caller the proposal's own search finds, now refuses inside an area."
  - id: F4
    disposition: fixed-differently
    reason: "Carried the proposal and named `readLayer` as the opening function, adding it under Edit. The opener is held through a pointer, as `Local` is, because a func field would make `Dirs` non-comparable and break `internal/shuttlecli/cli_test.go:1278`'s `!=`. The claim is narrowed to the load path, since `Set` and `TemplateUnder` keep plain reads."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Carried the proposal, and also covered `runRelay`'s own body and `orchPaused`: `lymcwd.NamedWorktree`'s recorded-anchor read (`internal/slackcli/wiring.go:374`) is a relay read under the hub that the deps-only search missed."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Round 1 fixer-report — plan

Each finding's premise was checked against the code before its change.
`lym loom validate-plan` answers `ok: true` after every change, F12's added Create line included, which settles that finding's unverified fact.

## Changes

- **F1** (card 23): `plan:internal/areaengine#SuperviseConfig` and `plan:internal/areacli#superviseCmd` added under Edit.
  The Intent now says `SuperviseConfig` carries the relay's start argv and the funcs `relayStatus`, `setPresence` and `relayConfigured`, which `superviseCmd` wires from `slackengine` and `hubgeom.SlackGeometryOf`/`SlackMachine`.
- **F2** (card 1): `Root.NewRun` added under Create; the Intent says it uses `newRun`'s name, mode and lock and holds the lock for the process's life, and that `lym area supervise` calls it on `OpenAreaRoot`'s root.
  `TestOpenRoot` gains a `NewRun` row.
  Card 12's Uses gains `internal/lymtemp#Root.NewRun`.
- **F3** (card 23), fixed differently: the ten readers and writers are under Edit, with `beamcli` and `orchengine` doc.go under Extends.
  The Intent routes them through `status` or `presence` and names the search.
  `status` now also answers presence, since the reads the proposal sends to it need that answer.
- **F4** (card 22), fixed differently: `LoadConfig` dropped from Edit; `configengine#Dirs`, `#LoadOrTemplate` and `#readLayer` added, with `configengine/doc.go` under Extends and the eight seam tests under Uses.
  The unverified function is `readLayer` (`internal/configengine/layers.go:611`), reached through `load` → `stackLayers` → `readLayers`; the Intent names it.
  The relay's wiring (`mentionWindow`) sets the opener.
  `Dirs` holds the opener through a pointer so that it stays comparable.
- **F5** (card 17): the area-root cwd refusal now applies only outside every area, and reads the host system temp directory `AreaRootPath` uses; `TestArea` gains the pane subtest.
- **F6** (card 22), fixed differently: the eleven proposed sites are under Edit.
  The Intent routes every relay-side forwarding read through a geometry-taking reader, drops `dropForwarding` for an area hub, puts the board, beam, pause and config reads on `OpenBeneath`, and names the search.
  `runRelay` and `orchPaused` are added for the recorded-anchor read.
- **F7** (card 18, overview): the `spawnDaemon` sentence is now a correctness halt reached by another hub's outbound worker, with a `TestArea` subtest, and `plan:internal/areacli_test#TestArea` is under Edit; `DobbyStart` stays a wiring guard.
  The overview's tests decision now separates the two refusals and widens `TestArea` to card 18.
- **F8** (card 17): `Claude.recordedHubAccountDirs` added under Edit with `claudeengine/doc.go` under Extends; the Intent leaves area hubs out of the walk and names the `hubregistry.Open` search.
- **F9** (card 9): `runAreaCapped` returns `killed, treeKilled, err`, with `killed` set as `runMemoryCapped` sets it; `runScopedPlatform` discards it; `TestAreaCapper` asserts `killed`.
- **F10** (card 22): `creelcli#daemonAnswers` added under Edit, dialing through `DialBeneath` outside every area.
- **F11** (overview): the import sentence rewritten as proposed.
- **F12** (card 15): `LowCPUWeight` added under Create; `scopeCPUWeight` is derived from it; `capMemory` passes it for a `run`.
- **F13** (card 17): the cross-hub creel sentence replaced as proposed.
- **F14** (cards 26, 22): the `EndProcess` bullet gains `lym reed attach`'s area branch; the `PATTERN-cli-cobra` change adds `lym area attach-client` and that branch to the interactive-handoff exception.
- **F15** (cards 23, 17): the relay's `RootCheck` exemption and its Edit line are removed from card 23, and `lym slack relay` from card 17's exempt list.
- **F16** (card 1, overview): the link and 0755 rows are cut, the estimate lowered to 0.05 seconds, and the overview's sum to about 2.6 seconds.

No test is added or changed in code this round, since the target is the plan, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM, the overview's packages-beyond list lacks `configengine`, `beamcli`, `orchengine`: fixed.
- fix-consistency, MEDIUM, the overview's import decision lacks areacli → `slackengine` and `orchengine` → `areaengine`: fixed.
- fix-consistency, LOW, card 1 ImpactSummary stale: fixed.
- fix-consistency, LOW, card 17 ImpactSummary stale: fixed.
- fix-consistency, LOW, card 23 ImpactSummary stale: fixed.
- fix-claims, MEDIUM, `lym slack login`'s pane refusal does not cover a shell window: fixed (card 23 has `login` refuse inside an area, with its Edit line).
- fix-claims, LOW, the claim that configengine opens "every layer file" through the opener: fixed (narrowed to the load path, naming `Set` and `TemplateUnder` as unchanged).
- fix-claims, LOW, card 18 says `RootCheck` "never runs": fixed ("never meets the area hub").
- fix-proposal, MEDIUM, a func field makes `Dirs` non-comparable: fixed (pointer-held opener; `internal/shuttlecli/cli_test.go:1278` compares `configengine.Dirs`).
- fix-affected-set, MEDIUM, `runRelay`'s `NamedWorktree` anchor read is unguarded: fixed (card 22 adds `runRelay` and `orchPaused`, and routes the anchor read through `OpenBeneath`).

## Disputed

None.

## Deferred

None.

## Rulings

None.
