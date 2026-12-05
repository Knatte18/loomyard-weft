```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list what calls, reads or describes it and whether the diff keeps that in step.

**Per change, the affected set:**

- **`hubevents.Recorder.Append` and `boardengine.RecordEvents` now return an error.** Callers that ignore it, such as `internal/configcli/events.go:43` and the dobby's `recordEvent`, keep their old behaviour. `internal/hubevents/doc.go` is updated (covered). The rule background `pattern/PATTERN-hub-events.md` "Never fails its verb" is not updated (finding F2).
- **`dobbyengine.EventRecorder` signature.** The wiring (`internal/beamcli/dobbyevents.go`), `events_test.go` and `reportflush_test.go` are updated. The compile gate covers any other test closure (covered).
- **Event fields `Class`, `Beam` and `Delivery`, and kinds `run-notice` and `report-flush`.** Event and Draft are encoded and decoded through the record (`record.go` `write`, `event.go` marshal and unmarshal). The digest in `internal/reportengine/digest.go:169,218` branches on kind generically, so it needs no change. `hubevents` doc is updated (covered).
- **The four new stopclass rows and the `set-triage-keys` text.**
  - `orchengine.autonomyTableKeys` maps both new setting keys (covered).
  - The `docs/overview.md` autonomy block is updated (covered).
  - `role-autonomy.md` fills its marker from `AutonomyTable()` at render time (covered).
  - `TestDecide_ActionRows` has the rows (covered).
  - `pattern/PATTERN-autonomy-table.md` needs no change (covered).
  - The set-triage-keys row's key set is mirrored as a hard-coded list in `internal/landingshed/finalize.go:962`, and the diff does not extend it (finding F1).
- **Keys `beam.orch_wake_batched` and `beam.report_batch_min`.**
  - `beamsetting` constants, the `ConfigSpec` categories, `LoadConfig` checks, `template.yaml` and the overview text are all done (covered).
  - `configreg` routes `CheckLoad` through `dobbyengine.LoadConfig` (`internal/configreg/configreg.go:159`), so `configengine`'s check refuses a non-batchable class (covered).
  - The new keys are not added to `TaskKeys`, which matches "no run's `run_settings` sets them" (covered).
- **`lymdirs.ReportMarkName` and `Geometry.ReportMarkPath`.** `hubgeom.DobbyGeometry` sets the path and the test harness uses it (covered).
- **`parseTriageTypes` renamed to `splitCommaList`.** All three call sites are updated (covered).
- **`internal/beamcli/dobbydeps.go` shrinks.** The ratchet entry in `cmd/lym/filelength_test.go` drops to 1565 (covered).
- **The new `[dobby report]` mail prefix.** No orch stencil lists dobby line prefixes for the orch to act on. `internal/heddleengine/board-policy.md` names only `[dobby triage]`, so there was nothing to extend (covered).
- **Commit messages.** Neither commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: the one assertion change in `hubevents_test.go` tightens a check, and the answer key asks for no bug fix (covered).
- **Declared PATTERN changes.** The directive declares none (nothing to check).

**Findings:**

- **F1: MEDIUM, `design`, `internal/landingshed/finalize.go:962`.**
  - The two new operator-only keys are missing from `unnamedBeamKeys`.
  - A task branch that changes `beam.orch_wake_batched` or `beam.report_batch_min` in its `beam.yaml` gets them named in Finalize's config-change notice. That notice tells the orch to "re-apply each change meant for the parent".
  - The diff puts both keys under the `set-triage-keys` row, which answers `operator` at every level. The notice therefore asks the orch to set a key the settlement table forbids it to set.
  - The four triage keys and `beam.autonomy` of that same row are left out of the notice for exactly this reason (doc comment at `finalize.go:935-936`).
  - Fix: add `beamsetting.OrchWakeBatchedKey` and `beamsetting.ReportBatchMinKey` to `unnamedBeamKeys`, and extend the doc line "beam.autonomy and the four beam.triage_ keys are never named either".
  - Evidence: `internal/landingshed/finalize.go:935-936` and `:962`; the diff's `internal/stopclass/actions.go` `ActionSetTriageKeys` row.
- **F2: LOW, `consistency`, `pattern/PATTERN-hub-events.md`, section "Never fails its verb".**
  - The background still says "The verb that made the event goes on as if the append had succeeded."
  - The diff now returns the append's error from `Recorder.Append` and has the dobby act on it: a batched event whose append failed is posted at once.
  - The diff updates `internal/hubevents/doc.go` to say so, but not the rule's background.
  - Fix: add one line to that section saying the error is returned, and that a caller may act on it without failing (the dobby posts the line at once).
  - Evidence: `pattern/PATTERN-hub-events.md`, "Never fails its verb" section; the diff's `internal/hubevents/record.go` `Append` and `internal/dobbyengine/reportflush.go` `batchEvent`.

No throwaway repositories were created.

**Tool calls:**
1. Grep for other users of the triage keys, dobby line prefixes in stencils, hub-event kind lists, and the PATTERN-hub-events and PATTERN-autonomy-table backgrounds. The manifest held none of these.
2. Read `finalize.go` lines 950–985, `board-policy.md`'s dobby lines and `PATTERN-hub-events.md` lines 25–50, to judge the hits from call 1.
3. Read `finalize.go` lines 925–949 and 985–1010, for the doc comment and use of `unnamedBeamKeys`, to confirm what leaving a key out of the list means.
