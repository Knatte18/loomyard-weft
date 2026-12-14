```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, I looked for every caller, reader, test, doc and rule document, and checked whether the diff leaves any of them wrong.

**Per change: what reads or describes it, and whether it is covered**

1. **`gateslot.TierSummaryLine` now adds `farm-throttled` after the host.**
   - Parsers: `tierSummaryPattern` and `tierDiscoveredPattern` in `internal/gateslot/runlog.go:66,69` both match `.*` over the host span. Covered.
   - Test: the new `TestTierSummaryLine` row. Covered.
   - Docs: `docs/gate-farm.md` and `docs/overview.md` were updated. Covered.
   - `internal/gatecli/countersdoc.go:15` is the package doc that spells out the summary line's host span. It still lists only `host local` and `host farm:&lt;machine&gt;` and does not mention `farm-throttled`. **Not covered.**
2. **`PlacementRecord.ThrottledUntil` (`throttled_until`).**
   - Writers: `placeRun`, and the local rerun in `runFarm`. Covered.
   - Readers: the trace in `notePlacement` and `throttleNote`. Covered.
   - No other Go reader of `PlacementRecord` exists (grep). `internal/gateslot/doc.go:100` describes the record generically, so it is not left wrong. Covered.
3. **New parameters on `farmTierRun`, `placeTier`, `weighMachines`, `startWait`, `runFarm` and `rerunOnFarm`.**
   - Every production caller was updated (grep). Covered.
   - Tests were updated: `TestFarmTierRun` and `TestPlaceTier_FarmRequestLostWithTheFarm`. Covered.
4. **New `lym gate farm throttle` group with `on`, `off` and `status` leaves.**
   - Mounted in `farmCmd`. The group uses `GroupRunE` and carries no audience; the leaves carry the operator audience. This is what `PATTERN-cli-cobra` asks for, and its "Behavior meant for the group name belongs on a leaf" line backs the `status` leaf. Covered.
   - Docs: `docs/gate-farm.md`, `docs/overview.md`, `internal/gatecli/doc.go` and the help text all use the `status` form. Covered.
   - Commit trailer: the form departs from the Goal's bare `lym gate farm throttle`, but no commit in the range carries a `Pattern-Departure:` trailer for it. **Finding.**
5. **New `lymdirs.FarmThrottleRecordName` and `FarmThrottleSlotLockName`.**
   - Both are named in `lymdirs`, and their callers are in `farmthrottle.go` and its test. This fits `PATTERN-lym-files`. Covered.
6. **New ticker wait in `farmthrottle.go`.**
   - `cmd/lym/daemonwakeups_test.go` lists the file, and the `pattern/PATTERN-daemon-wakeups.md` background lists the wait. Covered.
7. **`reedengine.BarState.Farm`, `@lym_farm_status` and the merged global push argv.**
   - `barStatePushes`, `PushBarState`, `composeBarState` and `sameBarState` are updated, along with the barstate and barpush tests. Covered.
   - Docs: `reedengine/doc.go`, `bar.go`, `barstate.go` and `docs/overview.md:747` are updated. Covered.
8. **`bindingArgvs` gains a farm-click parameter; new `@lym_farm_click_command` pin.**
   - Every caller is updated: `bindings.go`, `bindings_test.go` and `windowsize_test.go`. Covered.
   - The `set-option` counts in `attach_test.go` and `windowsize_test.go` go up by exactly one, for the new unset pin. That matches the code. Covered.
   - The pin test (`TestPinBindingsLocked`) and the unset lists are updated. Covered.
9. **`composeFarmClickCommand`.**
   - The `panebin_test` rows for the click line and the unresolvable binary are added. Covered.
10. **The farm click and `on`/`off` share reed constants** (`FarmThrottleVerb`, `FarmThrottleOnVerb`, `FarmThrottleOffVerb`, `FarmThrottledWord`).
    - They are used by the cobra `Use` strings, the click line, `farmThrottledCondition` and `farmBarText`. Covered.
11. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.

**Findings**

1. **LOW · consistency.** No `Pattern-Departure:` trailer for the `status` leaf.
   - Location: commit `44a96c1a13ae8fed8b6a7b5ceb9cc777c377edf6` and `internal/gatecli/farmthrottle.go:729-761`.
   - The Goal says the bare `lym gate farm throttle` prints the state. The diff moves the listing to a `status` leaf.
   - `pattern/PATTERN-cli-cobra.md` (the Cobra subtree bullets) does forbid the Goal's form: "Any other group carries no audience, prints help on a bare call and refuses a mistyped subcommand. Behavior meant for the group name belongs on a leaf such as `show`."
   - The commit message gives the reason in prose only. No commit in the range carries `Pattern-Departure: PATTERN-cli-cobra`, so the departure is not recorded the way the rubric asks.
   - Fix: add a new commit carrying a `Pattern-Departure: PATTERN-cli-cobra` trailer that names the moved listing. Keep the code as it is.
2. **LOW · consistency.** The summary-line description in the package doc is stale.
   - Location: `internal/gatecli/countersdoc.go:15`.
   - The line reads: "That line names the host the tier ran on, `host local` or `host farm:&lt;machine&gt;`, and a carried tier names none."
   - `gateslot.TierSummaryLine` (`internal/gateslot/runlog.go:1142-1155` in the diff) now adds `farm-throttled` after the host for a run placed under a throttle. This doc does not say so, while the function's own doc and `docs/gate-farm.md:426` do.
   - Fix: add the `farm-throttled` marker to that sentence.

No throwaway repositories were created.

Tool calls:
1. Grepped for summary-line host readers, docs naming bar options, and docs or patterns naming `gate farm` verbs. My context lacked the readers outside the diff.
2. Read `countersdoc.go:8-22` and grepped for summary-line regex parsers, docs and the gate-farm pattern. I needed the summary-line description and parsers that were not in my context.
3. Grepped for `gate test: tier` parsers and `PlacementRecord` readers. I needed the full set of record and line readers.
4. Read `gateslot/doc.go:92-108` and the bar mentions in `overview.md` and `PATTERN-reed-panes.md`, and grepped the CLI tree tests. I needed the PlacementRecord doc and the bar docs that were not in my context.
