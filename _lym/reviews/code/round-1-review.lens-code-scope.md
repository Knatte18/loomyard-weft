```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the Goal points of the decision record, which has no `Added after Discussion` entries and no `## Rulings`.

**Per change: the decision it traces to**

- **C1. The throttle verbs.** `farmThrottleCmd`, `farmThrottleSetCmd`, `runFarmThrottleSet`, `applyFarmThrottle`, `setFarmThrottle` and `pickFarmMachine` in `farmthrottle.go`, plus the `farm.go` AddCommand and the lymdirs `FarmThrottleRecordName` and `FarmThrottleSlotLockName`. Traces to Goal point 1 (`throttle on [--for] [&lt;machine&gt;]`, `off`, 4h default, kept as machine state).
  - The SSH-host alias and the default to the hub's own farm machine inside a hub go past the Goal's wording ("with one farm machine paired the name may be left out"). The hub default is forced by Goal point 4: the click names no machine, so it must still work when several farm machines are paired. The host alias is a naming convenience inside the `&lt;farm machine&gt;` argument the Goal leaves unspecified. Not a finding.
- **C2. The `status` leaf** (`farmThrottleStatusVerb`, `runFarmThrottleStatus`, `farmThrottles`) and the group's bare call printing help through `GroupRunE`. Traces to Goal point 2, in a form the Goal does not name. See finding F1.
- **C3. Placement under the throttle.**
  - In `farmchoice.go`, `weighMachines` weighs the farm as one slot and `startWait` goes through `requestFarmLease`.
  - The new `holdThrottleSlot` and `throttledLease`.
  - `farmTierRun` gets its `throttled` argument; in `farmroute.go`, `runFarm` and `rerunOnFarm` thread it through; `placeRun` reads `farmThrottle`.

  Traces to Goal point 1 (one slot and `-p=2` for every tier sent there, from every hub on this machine).
- **C4. Saying so in the placement record and the report line.** `PlacementRecord.ThrottledUntil`, `throttleNote`, `TierSummaryLine`, `shown.Placement` in `run.go`, the `notePlacement` trace field, and the local rerun copying `ThrottledUntil`. Traces to Goal point 3.
- **C5. The bar field and click.**
  - gatecli: `FarmBarLine`, `farmBarText`, `primeGateHost`, `throttleEnd`.
  - reedcli: the `farm` source in `barpush.go`.
  - reedengine: `BarState.Farm` and the `barStatePushes` and `PushBarState` changes; `farmStatusOption` and `farmFieldFormat` in `bar.go`; the `FarmThrottle*` constants; `farmClickCommandOption` and the `bindingArgvs` farm branch; `composeFarmClickCommand`.
  - The hidden `--socket`, `--tmux` and `--client` flags, and the `RequestBarRefresh` and `ShowToggleOutcome` calls.

  Traces to Goal point 4: the bar shows whether a farm is connected, the gate_host mode and the throttle's end, and a click runs the same verb as the terminal. The hidden flags and the outcome toast are forced by the click.
- **C6. Docs.** The new section in `docs/gate-farm.md` and the `docs/overview.md` lines trace to Goal point 5. The `reedengine/bar.go` and `doc.go` text is the status bar's doc, also Goal point 5. `gatecli/doc.go` is forced by C1 and C3.
- **C7. Daemon-wakeups.** The `cmd/lym/daemonwakeups_test.go` list entry and the `pattern/PATTERN-daemon-wakeups.md` bullet are forced by C3's new ticker in `holdThrottleSlot`.
- **C8. Tests.** `farmthrottle_test.go`, the new `TestFarmTierRun` and `TestTierSummaryLine` rows, the `farmchoice_test` signature edit, and the `barpush`, `barstate`, `bindings`, `panebin`, `attach` and `windowsize` test edits are forced by C1–C5.
- **C9. Formatting.** Commit 77140191 traces to no Goal point; it is a format pass over the changed source files.

**Per Goal point: the changes that build it**

- **G1 (on/off/`--for`, one slot and `-p=2`, every hub on this machine, machine state, config applies otherwise):** C1, C3.
- **G2 (bare `lym gate farm throttle` prints per-machine status):** C2, as a `status` leaf, not the bare call (F1).
- **G3 (placement record and report line say so):** C4.
- **G4 (bar field with connected, gate_host and throttle end; a click toggles; other fields read-only; same verb):** C5.
- **G5 (gate-farm.md describes the throttle; the status bar's doc describes the field):** C6.
- **Out of scope (detecting a game):** no change touches it.

**Findings**

- **F1.** Severity LOW, class `scope`.
  - Location: `internal/gatecli/farmthrottle.go`, `farmThrottleCmd` (diff piece 004, lines 733–761, where `RunE: clihelp.GroupRunE` sits at line 744 and the `status` leaf at 746–759), plus commit 44a96c1a.
  - Summary: Goal point 2 asks the bare `lym gate farm throttle` to print the status. The diff prints help there and moves the listing to a `status` leaf, and no commit in the range carries a `Pattern-Departure:` trailer for this difference from the Goal.
  - The departure itself is sound: `pattern/PATTERN-cli-cobra.md` (Cobra subtree bullets) says a non-invocable group "prints help on a bare call and refuses a mistyped subcommand. Behavior meant for the group name belongs on a leaf such as `show`." So the constraint wins over the Goal. Only the missing trailer is the gap. The 44a96c1a message gives the reason in prose ("breaks the CLI tree's rule that a group's bare call lists its leaves") but names no entry.
  - Evidence: diff piece 004 lines 733–761; `git log 00a3da6d..HEAD` output (no trailer on any commit); `pattern/PATTERN-cli-cobra.md`.
  - Fix: add a new commit (never an amend) whose message carries `Pattern-Departure: PATTERN-cli-cobra — a group's bare call prints help, so the status listing is the status leaf`.

No Goal point is left unbuilt, and no change outside the forced edits and the format commit traces to no Goal point.

Tool calls: none.
