```yaml
lens: code-affected-set
outcome: reported
```

I checked each change the diff makes for the callers, tests, docs and rule files it affects. Two test-side members are left uncovered, both LOW; the rest is covered.

**Per change: what it affects, covered or not**

- **`Bolt.Push` returns `([]ReplayLoss, error)`:** every caller is updated, so this is covered. That is `configcli/hubwide.go`:171 and :251, `hubforge/hub.go`:388, `boardengine/sync.go`, `boltreplay_integration_test.go` and `pushreplay_integration_test.go`. The search found no stale doc or comment citing the old signature.
- **`PushRecorded` records losses in `rec`:** the boardengine caller takes them (`pushOwnerCommit`). The other callers are `fabriccli/fabric.go`:733, `fabriccli/shortname.go`:55 and `fabricengine/clone.go`:773. They leave the losses untaken, and `reportReplay` still logs them, which is the "only log" rule F22 sets. Covered.
- **`logReplay` renamed to `reportReplay`:** both call sites are changed (`pushclassified.go`:1096, `runners.go`:447), with no stale references. Covered.
- **`Mutations.TakeReplayLosses` and `ReplayLoss`:** `fabricengine/doc.go` is updated. Covered.
- **`CommitPathsHeld` (new):** its one caller is `hubevents/record.go`. Covered.
- **`pushOwnerCommit(boardDir, …)` signature:** callers in `board.go`, `ownerset.go` and `registrysetter.go` are updated. Covered.
- **`pullBolt(hubRoot, boardDir, slug)`:** its one caller, `dobbydeps.go`:504, is updated. Covered.
- **`intakeClose(out, b, …)`:** `intake.go`:179, `intake_test.go` and `intakestrand_test.go` are updated. Covered.
- **The `why` payload key on the writing board verbs:**
  - The `Use` tokens match the declared payloads.
  - `TestPayloadUse_MatchesDeclaredKeys` rows are updated (remove, set-status, upsert).
  - The `payloadLegend` text is updated.
  - `boardcli/doc.go` still documents `--board-path`, so the sentence dropped from the long help leaves no stale doc.
  - Covered.
- **`report.event_retention_days`:** `template.yaml`, `config.go`, `reportconfig/doc.go`, `config_test.go` and `docs/overview.md` are updated. The only other reader is `reportcli/doc.go`:27 and `keynames.go`:9. Both cite only the cost key, which is still true. Covered.
- **`lymdirs` constants:** used only by `hubevents.FileRel`. Covered.
- **The new tracked file under the Bolt's `_lym/events`:** the event replayer is registered in `cmd/lym/main.go` and in `boardkit.InstallReplay`. That covers production and the boardkit test kit.
  - Three test binaries register `FabricReplay{}` alone and are not covered (F2).
  - The pre-run guard test lists the required replayers without the new one, so it is not covered (F1).
- **The board write section, `SetRunStatus`, `writePushed` and `AppendReplayLosses`:** the "Event record" section of `boardengine/doc.go` and the `AppendReplayLosses` lines in `catchup.go`, `dobbydeps.go` and `ownerset.go` are updated. Covered.
- **`boardkit` import list doc:** updated. Covered.
- **Declared PATTERN changes:** `PATTERN.md` carries the `PATTERN-hub-events` line with the declared text, dropping only the usual "(new)" marker. `pattern/PATTERN-hub-events.md` is added, and `PATTERN-sole-parsers.md` lists hubevents. Landed.
- **Repository rules:** hubevents has its `doc.go` and a `docs/overview.md` line, and the file is named only through `lymdirs` constants. Covered.
- **Commit messages and departures:** the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The answer key asks for no bug fix, and no test's limits were loosened. Covered.
- **Stencil wording:** the diff changes no stencil. Not applicable.

**Findings**

- **F1.** LOW · consistency · `cmd/lym/prerunseams_test.go`:60
  - The guard test that pins the root pre-run's required Bolt replayers still lists only `boardengine.FabricReplay` and `heddleengine.Replayer`.
  - The record's constraint says the event replayer is registered wherever the board's is. Nothing pins the new registration at `cmd/lym/main.go`:184, so dropping it goes uncaught.
  - Evidence: `prerunseams_test.go`:20 and :60; `main.go`:181–184.
  - Fix: add `"hubevents.Replayer"` to the list at :60 and extend the doc comment at :20 to match.
- **F2.** LOW · consistency · `internal/boardengine/holdwrite_integration_test.go`:34 and :445, `ownerset_integration_test.go`:166, `registrysetter_integration_test.go`:20
  - These test binaries register `FabricReplay{}` without `hubevents.Replayer{}`.
  - They drive the paths that now append replay losses. Two holdwrite cases at :403 and :425 are named for a replay that lost a write.
  - The constraint says every process that registers the board's replayer registers the event replayer. These tests run without it, so a replay there sends the event commit to the cherry-pick path instead of the by-line merge.
  - Fix: register `hubevents.Replayer{}` beside `FabricReplay{}` at each of those sites.

**Tool calls**

1. A grep across docs, tests and help for stale `Push`/`logReplay` references, readers of the report key, assertions on the `--board-path` help text, and boardengine tests that register `FabricReplay` alone. The manifest held no repo-wide sweep for these.
2. A read of that grep's saved output, since it was too large to show inline.
3. A grep of `reportcli` docs and key names, and of the three `FabricReplay`-only tests, to see whether they reach replay-loss paths. The manifest had not read them.
4. A grep for tests and docs that list the registered Bolt replayers. This found the `cmd/lym/prerunseams_test.go` guard, which the manifest lacked.

I created no throwaway repository.
