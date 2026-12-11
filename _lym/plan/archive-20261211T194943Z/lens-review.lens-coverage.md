```yaml
lens: coverage
outcome: reported
```

Coverage lens: does every decision and acceptance criterion have a carrying card and a test that would fail if it broke?

**Findings**

1. **MEDIUM. D2, card 3 (`loomCLI.wire` hooks). The level-to-row mapping of the two new Bouncer hooks is never tested at a read level.**
   - `TestWire_DefaultConfig` checks the hooks only over a level that does not read. There `blocking-escalate` answers `lym` and `accept-held` answers `held`, so both hooks answer true.
   - So a wire that swaps the two rows still passes. So does one that builds its reading from the level alone and drops the overrides (card 7's "pass the reading whole").
   - After card 8, a swapped `SpentBudgetEscalates` answers false at `full`, and lym auto-accepts over an open BLOCKING finding. D2's rationale says that row exists to stop exactly this, so it is a critical break.
   - The Bouncer flow tests in card 3 fake both hooks as plain booleans, so they cannot see it either.
   - Evidence: card 3 Intent ("`TestWire_DefaultConfig` asserts … true over its level that does not read"); `internal/loomcli/wiring_test.go:258-261`; `internal/loomcli/wiringfamily_autonomy_test.go` (`TestWiring_RunAutonomyForcesTheRunsKeysOverABeamHub`, tier1, already calls `c.wire` with the beam at `full`).
   - Fix: extend that tier1 test. At `full` it asserts `c.env.SpentBudgetEscalates()` true and `c.env.HardCapOperatorAlone()` false. With the Bolt or beam file holding `accept-held@full: held`, it asserts `HardCapOperatorAlone()` true.

2. **MEDIUM. D8/D9, card 6 (`TaskSettingChainFromBoard` sets `Beam`). No planned test checks that the real chain builder marks beam places.**
   - `TestLookupAutonomyCells` hand-builds its chains.
   - Card 7's new `TestAutonomy` row and card 10's tier1 steps use the prime's Bolt file only.
   - Card 11's hub has a task pair, but no lookup reads a beam there.
   - If the builder never sets `Beam`, every beam's overrides drop out silently, and so does the absent-beam unread place. A narrowing `accept-held@full: held` in a beam is then lost, and the orch accepts over BLOCKING. D9's Bound ("a narrowing override … in a beam absent from this machine, is never lost") exists to prevent exactly that.
   - Evidence: card 6 Edit `internal/hubgeom#TaskSettingChainFromBoard`, and its test uses `buildChain`; card 7 `TestAutonomy` row (Bolt only); `internal/hubgeom/tasksetting.go:47`.
   - Fix: add a row to `TestAutonomy` (tier1) or `hubgeom/tasksetting_integration_test.go`. A task under a beam whose tracked beam.yaml sets an override should read it with the beam file as its source.

3. **LOW. D11, card 13. The README link sits on a different table from the one the record names.**
   - The record says "the README's hub settings table links it from the Autonomy cell".
   - Card 13 puts the link in the root row's Autonomy cell, through `boardView.settingCells`, which is the beams' table. `hubSettingsTable` has no Autonomy row (`internal/boardengine/beammodes.go:342-358`).
   - The card should name this choice explicitly as its reading of the record. Otherwise it should add an Autonomy row to `hubSettingsTable` carrying the link.

**Mapping (all else carried)**
- **D1**: card 14 (review). Refusal wording is in card 3 (`operatorSettles`, `decideVerbs`; `bouncer.go:1804`, `bouncerdecision.go:357` are the only code hits) and card 10.
- **D2**:
  - cells: card 8 / `TestDecide_ActionRows`
  - `blocking-escalate` row: card 2
  - hook split and at-hard-cap fact: card 3, tested by `TestBouncer_AutoAccept`, `TestBouncer_HardCapAwaitsOperator`, `TestEscalationEligible` and `requireEscalationState`
  - circling refusal: card 10, tested by `TestCirclingVerb_Refusals` and the tier1 pair-hub steps
- **D3**: card 8 test, card 14 prose.
- **D7**: card 9, `TestActionRows_DeclareTheirEnforcement`. Every `code` row's constant is referenced in production Go outside the excluded files.
- **D8**:
  - key, check and landing skip: card 5, tested by `TestConfigOverRealHub` and `TestFinalize_ConfigChangeNotice`
  - resolver: card 6 test
  - `run_settings` refusal: real, since `configreg/runsettings.go:479` `checkLocalDocument` calls `ValidateLocal`
  - task-strand guard: card 11
- **D9**: card 4 table test; card 7 readers; card 8 override rows.
- **D10**: card 14 (review).
- **D11**:
  - table and JSON: card 12
  - page and re-render: card 13. `touchesBoardSetting` cuts at the first dot (`configcli.go:867-869`), so a write of `autonomy_cells.<cell>` matches the shown key.
- **D12**, PATTERN: card 15 (review).
- **Constraints**: `end-review` closed to overrides (card 4 `noOverride`); refusals name their ways forward (cards 5, 10, 11).

Outside my lens: card 10's tier1 step with an unparseable Bolt beam.yaml may trip another beam config load in the circling pre-run before it reaches the refusal. Row-validity should check that.

**Tool calls**
- Searched production Go for references to each `code` row's constant, and read `touchesBoardSetting`. Context lacked whether every `code` row passes card 9's scan, and how a dotted key matches a shown key.
- Searched for level-change wording, and read the function list of `configreg/runsettings.go`. Context lacked any remaining "change the level" text, and whether a `run_settings` block goes through `ValidateLocal`.
