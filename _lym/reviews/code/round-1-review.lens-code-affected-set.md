```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what reads or asserts each thing the diff changes, and whether the diff left any of it wrong.

**Per change, the set found and whether it is covered**

- **Pool from policy and `Hello.Slots` as the pool** (`farmserve` scheduler, `admit`, `dial.serve`)
  - `farmserve` doc.go, serve.go, modes.go and handoff.go comments: updated.
  - `farmwire` Hello doc: updated.
  - `farmlisten` accept.go:325 copies `hello.Slots` into `Farm.Slots` at Hello time only.
  - Readers of `Farm.Slots`:
    - gatecli farmroute.go:124: covered by the `Pool` seed.
    - gatecli farm.go:736 (`lym gate status` "slots"): left stale, see F1.
    - farmlisten state.go:232 `Farm.Slots`: no doc, nothing to fix.
  - Integration tests (farmkit, gatecli, farmlive, ownuser) moved to policy caps: covered.
- **`QueueReport.Pool` and `ProtocolVersion` 17**
  - farmwire pairing_test field list: updated.
  - `sameAdmission`: updated.
  - farmroute trace: updated.
  - farmchoice.go:534–537 throttle overrides `report.Slots` but leaves `Pool`. Only the trace reads `Pool`, so no finding.
  - No test or doc pins the protocol at 16.
- **Handoff carries no count; no drain for more slots; entry passes no `-slots`**
  - farmwire doc, messages.go, pairing.go: updated.
  - farmserve handoff and modes docs: updated.
  - gatecli farmdoc.go, farmssh.go and `farmStartCmd` help: updated.
  - docs/gate-farm.md:9 and the 694–711 block: updated.
  - `TestHandoff` and pair_integration test: updated.
  - A search for "fewer slots", "more slots", "keeps the larger", `offersSlots`, `farmSlotsLine` and `farm_slots` (bar the new trace field) finds no stale statement.
- **`gate.farm.slots` retired, drop entry, warning**
  - Template, `FarmConfig`, `farmFile`, decode, keynames, gateslot doc.go and the `ConfigSpec` comment: updated.
  - configreg_test machine-key list: updated.
  - gatecli pair.go, farmthrottle.go help and docs/overview.md: updated.
  - No other reference to `farm.slots` or `FarmSlotsKey` remains in internal/, cmd/ or lymnet/.
  - docs/research/farm-tier2-after-throttle.md:13 mentions `farm.slots` as history. The change does not act on that study, so its preamble needs no update.
- **`CrossMove.Drop` and `yamlengine.MoveDropped`**
  - Consumers: configsync crossmove.go (updated), configreg runsettings `crossMoveTable` and `moveLines` (updated).
  - `RetiredModules` only acts when `Key == ""`, so the drop entry is unaffected.
  - hubreconcile walk.go:771 and events.go:34 only list paths; duplicates of gate are harmless.
  - configsync.go:296 switches over the outcomes of a module's own `MovedKeys`, which never map to the empty path, so it needs no case.
  - configengine doc.go and layers.go: updated.
  - pattern/PATTERN-config-layers.md: updated, but the edit changes the entry's Rule line, see F2.
- **`lym peer approve` pool fields**
  - peercli cli.go help, doc.go, verbs.go and cli_test: updated.
  - `Record.Pool` reads `record.Peers`; revoked peers sit in a separate `Revoked` list (record.go:81), so the sum is right.
- **Commit messages**: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is called for, bar the PATTERN rule edit in F2.

**Findings**

- **F1**
  - Severity LOW, class consistency, location `internal/gatecli/farm.go:736`.
  - Summary: `lym gate status` reports a farm's `slots` from `farmlisten.Farm.Slots`, which is set once from the Hello (`lymnet/farmlisten/accept.go:325`). Now that the pool resizes live with approvals, that figure goes stale after an approval. Before this change the pool was fixed at start, so the Hello figure was always current.
  - Fix: report the held queue report's `Pool` (falling back to `Farm.Slots`), or say that the figure is the pool at connect.
  - Evidence: `internal/gatecli/farm.go:736`, `lymnet/farmlisten/accept.go:325`, `lymnet/farmserve/dial.go:352`.
- **F2**
  - Severity MEDIUM, class decision, location `pattern/PATTERN-config-layers.md:7`.
  - Summary: the diff rewrites the Layers entry's `Rule:` line, adding "or its entry is a drop entry" to the reconcile-removal exception. That changes a PATTERN rule's text, and the directive declares no PATTERN change. The parent's 2026-12-18 entry chose the drop form because "The alternative changes a PATTERN entry", so whether this rule edit is licensed is the parent's call.
  - Fix: leave the edit in place and defer to the run's parent, to rule whether the Rule-line wording counts as a PATTERN change or as the background description the drop form forces.
  - Evidence: `.lym/burler/review-867772009/diff/014-pattern.diff:9-10`, `_lym/discussion/decision-record.md:52-54`.

**Tool calls**

1. Grep for stale slot-count wording (fewer or more slots, larger count, `farm_slots`, removed helpers). The manifest had no repo-wide search for leftovers.
2. Grep for derived-slot wording, plus the research study's preamble and index entry. Needed to judge PATTERN-research-preamble.
3. Grep of farmlisten `Farm.Slots` docs, protocol-16 pins and readers of queue slots or `Pool`. The manifest lacked the listener's Farm doc and pins.
4. Read of farmlisten state.go Farm, farmchoice throttle report, gatecli `farmStatusOf` and modes.go slots lines. These are readers of the Hello slots one hop beyond the manifest.
5. Grep for other switches over move outcomes, and for status slot wording in gate-farm.md. Needed to check other consumers of `MoveOutcome`.

I created no throwaway repositories.
