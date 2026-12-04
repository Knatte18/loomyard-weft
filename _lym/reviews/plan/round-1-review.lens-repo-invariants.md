```yaml
lens: repo-invariants
outcome: reported
```

My lens was repo-invariants: for each card, the shared-struct seam tests, tier tags, doc text the card makes false, and whether each card can pass its own gate after the cards before it.

**Per card, each invariant checked:**

- **Card 1**
  - Seam allowlists: held.
    - `dobbyengineAllowedImports` already admits `internal/stopclass` (`internal/dobbyengine/seam_enforcement_test.go:45`).
    - Card 1 itself lists `orchengineAllowedImports`.
  - Test fixtures holding the old values: held.
    - The boolean `AutonomyKey: true` rows of `TestMoveHubDefaultsToPrime` are a listed test (`internal/dobbyengine/hubdefaults_test.go:61-63,133-135`), and its rewrite clause covers them.
    - `config_test.go:200` `got.On()` sits in the listed `TestAutonomyLevels_EveryCheckingPathTakesTheThreeLevels`.
    - The `orchengine` and `orchcli` `paths.Autonomy` stubs sit in listed tests (`prompt_test.go:61`, `resumecontext_test.go:122`, `watcher_test.go:680,1576,1654`, `start_test.go:1604`).
  - Doc text (`stopclass`, `dobbyengine`, `orchengine`, `orchcli`, `beamcli`, `reedengine`, `hubgeom`, `arbiterstop` doc.go): held, all listed.
  - Card order: held. `On()` stays until card 5, and `AutonomyFullText` stays until card 5.
- **Card 2**
  - `TestReinterpretAutonomyFull`'s row "a boolean autonomy comes back unchanged" (`reinterpret_test.go:490-493`): held, since card 2 keeps it asserting `ReinterpretAutonomyFull` alone.
  - Doc text for `dobbyengine`, `configreg`, `hubreconcile` and the two file headers: held.
- **Card 3**
  - `export_test.go`'s `TableActions` is listed, and `PATTERN-leaf-packages.md` is extended: held.
- **Card 4**
  - `sheddriver.Deps.Autonomy` changes shape. Its test stub `stopidentity_test.go:196` is the `driveHaltRun` harness the card names: held.
  - `arbiter_test.go:74` and `call_test.go:295` stay valid through the alias: held.
  - File-length ratchet: **broken**, see F1.
- **Card 5**
  - `boardengine` gains the `stopclass` import. `boardengine` has no import allowlist; its `store_test.go` "allowlist" covers upsert fields only: held.
  - The `.On()` callers in tests (`tasksetting_test.go:49` `lookupAsText`, `config_test.go:200`) are listed: held.
  - `severe_test.go:1362` "beam.autonomy is on" sits in the listed `TestSevereHalts_SlackReachWarning`: held.
- **Card 6**
  - `PATTERN-config-layers.md` is listed: held.
  - `boardengine/doc.go:189` says the intake row shows `triage_wait_h` as the prime resolves it, which stays true for the board view: held.
- **Card 7**
  - `orchrole.OnDemand` loops (`prompt_test.go:129`, `contracts/stencils/registry_test.go:29`): held.
  - No import cycle: `loomengine`, `driftengine` and `beamsetting` don't import `orchengine`. Held.
- **Card 8**
  - `dobbyengine.Deps` gains `Triage`: no reflective seam test covers `dobbyengine.Deps`, so held.
  - Adding `role-triage.md` to `OnDemand` is picked up by the existing range loops (`prompt_test.go:129`, `registry_test.go:29`): held.
  - File length: **broken**, see F1 and F2.
- **Card 9**
  - The scan test sits in `stopclass_test`, and the leaf scan covers production imports only: held.
  - Tier tag: the card states tier0 but names no file. The existing `stopclass` test files carry `tiergate.Require`: held.

**Findings:**

- **F1 — BLOCKING, class design, location: cards 4 and 8, no card targets `cmd/lym/filelength_test.go`.**
  - Summary: cards 4 and 8 edit files on the file-length ratchet, but no card edits the ratchet's entries.
    - Card 4 edits `internal/loomcli/wiring.go` (entry 1725) and `internal/sheddriver/drive.go` (entry 1393).
    - Card 8 edits `hubDobbyDepsStarting` in `internal/beamcli/dobbydeps.go` (entry 1596).
  - Under PATTERN-file-length, a listed file that grows fails, and one that shrinks fails until its entry is lowered. So any change to those line counts breaks `cmd/lym/filelength_test.go`.
  - Evidence: `cmd/lym/filelength_test.go:31,49,57`; `pattern/PATTERN-file-length.md` Enforcement section.
  - Fix: give the cards that change those files the `cmd/lym/filelength_test.go` ratchet entries as a target, lowering each entry to the new count, and keep each listed file from growing.
- **F2 — MEDIUM, class design, location: card 8, `internal/dobbyengine/loop.go`.**
  - Summary: `loop.go` is at 992 of the 1000-line cap and is not on the ratchet. Card 8 adds the `Deps.Triage` field with its doc and a second triage-step block in `daemon.tick` beside the intake block. Neither the card nor the overview plans room for that growth, which can push the file past the cap.
  - Evidence: `wc -l` gives `internal/dobbyengine/loop.go` 992; `loop.go:238-240` (the `Intake` field) and `loop.go:886-894` (the intake tick block).
  - Fix: card 8 says where `triageStep`'s wiring lives so `loop.go` stays at or under 1000, for instance `TriageDeps` and its tick block in `triage.go`, or the `IntakeDeps` comment shrunk to match.

**Tool calls:**
1. Grepped for reflective seam tests over `Deps` and for users of the `Autonomy` seam, and read the start of `stopclass`'s leaf test: the manifest had none of them.
2. Searched `_test.go` files and yaml/json/md fixtures for old level values outside card 1's search pattern: the manifest ran card 1's search on production code only.
3. Found the enclosing test of each fixture hit, read the `TestReinterpretAutonomyFull` rows, the tier tags, and `pattern/` and doc.go text on triage: these were one hop past the manifest.
4. Grepped for import allowlists in the touched packages, `.On()` callers in tests, loops over `OnDemand`, and a PATTERN test registry: needed for the seam and order checks.
5. Read the `dobbyengine` and `boardengine` allowlist sections: needed to see whether they bound imports.
6. Read the rest of `dobbyengineAllowedImports`: needed to confirm it admits `stopclass`.

I created no throwaway repositories.
