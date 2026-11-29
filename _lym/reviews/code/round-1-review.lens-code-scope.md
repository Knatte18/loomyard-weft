```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. Trace each hunk of the diff to the goal points of the board entry, and find unrequested changes and decisions that no change builds.

**Decisions.** These are the goal points under `## Goal`. The record holds no `Added after Discussion` entries.
- **G1 `weaver-ladder-sonnet-first`:** the shipped ladder becomes `sonnet[medium]` then `opus[medium]`, and the template comment drops the Haiku reasoning.
- **G2 `weaver-dag-batching`:** batches may hold non-adjacent cards without breaking a DAG edge. Cards that touch the same files or packages go together. A card's dependencies sit in an earlier batch, or earlier in the same batch. A budget of about 200k, from the cost estimate, bounds each batch.
- **G3 `weaver-batch-reads-own-slice`:** the prompt renders the card, Shared Decisions, Rename mechanic, the Card Index lines of the cards it uses, the decisions it cites, and a pointer to the whole record. The start-of-batch context is measured before and after on one bench run.
- **G4 `weaver-journal-carries-reads`:** the report adds the files and spans it needed, each with a line on what it holds, to the journal. The next batch reads them directly. Re-read tokens are measured before and after.
- **G5 `weaver-batch-tests-own-packages`:** the batch gate runs only the cards' packages and the tests the cards name. The main packages and wider tiers run once, at the plan-level verify. Test time per batch is measured before and after.

**Per change:**
- **C1** `internal/weaverengine/template.yaml` ladder and its comment, plus `config_test.go` (Ladder, ResolveLadder) → G1.
- **C2** `internal/batcher/dag.go`, `registry.go` (the `dag` constructor and the shared `costParamsFromProfile`), the `dag` profile in `template.yaml`, `dag_test.go` and `config_test.go` rows → G2.
  - The `boundary.go` extraction of `conflictsWithEarlier`, the `batcher.go` interface doc and `doc.go` are forced by G2.
- **C3** `weaverengine/template.yaml` `batch_profile: dag` and its comment → G2.
  - Forced by C3: `config_test.go`'s BatchProfile, `loomcli/wiring_test.go`, `contracts/specs/implementer-spec.md`, `docs/overview.md`, and the `weaverengine/doc.go` paragraph saying batch numbers need not ascend.
- **C4** `render.go` (slice rendering, `usedCardEntries`, `citedDecisions`, `journalText`, the `Plan` input), the stencil's "What this prompt already carries" section with its pointer to the record, and `discussionparser.DecisionTexts` with its test → G3.
  - Forced by C4: `run.go` passing `Plan`, the `shuttleparity` fixture, `render_test.go` and `weaverengine/doc.go`.
  - Appending every added-after-Discussion entry goes past "the decisions the card cites". I count it as part of "the decision record's decisions", because added entries amend them. Not unrequested.
  - Rendering each own card's Card Index entry is forced by the stencil's existing fallback to the one-line intent.
- **C5** `runplan/report.go` (`Reads`, `ReportRead`, validation), `report_test.go`, `journal.go` `JournalEntry`, `record.go`, `journal_test.go`, and the stencil's `reads:` field and journal `Reads:` wording → G4.
- **C6** `strand.go` (`batchGateCall`, one gate entry), `resume.go` (`stoppedBatchGatePasses`), `run.go` (dropping `last`/`MapPartition`), `render.go` (batch gate as a `card` call, `LastBatch` removed), the stencil's batch-gate wording, and the stencil's new `**Verify:**` step → G5.
  - Forced by C6: the `export_test.go` removal, `run_test.go`, `reentry_test.go`, `render_test.go` and `weaverengine/doc.go`.

No change traces to nothing. No commit carries a `Pattern-Departure:` trailer, and none is needed.

**Per decision:**
- **G1:** C1. Fully built.
- **G2:** C2 and C3. Partly built: see finding 2.
- **G3:** C4. The measurement is not built (finding 1).
- **G4:** C5. The measurement is not built (finding 1).
- **G5:** C6. The measurement is not built (finding 1).

**Findings**

1. **MEDIUM, class `scope`, `_lym/landing/summary.md` "Design decisions":** none of the before-and-after measurements the entry asks for are made.
   - G3, G4 and G5 each ask for one bench run, measuring start-of-batch context, re-read tokens and test time per batch.
   - The diff makes no measurement, and the summary defers them to a follow-up note.
   - The record holds no added entry that approves the deferral, and the summary does not present it as a parent correction.
   - This is one gap across three goal points, so it is filed once.
   - Evidence: `_lym/discussion/decision-record.md` (the "Measure … before and after on one bench run" lines under G3, G4 and G5) and `summary.md` ("The before-and-after measurements are not part of this change … filed for a follow-up as the note `weaver-tuning-bench`").

2. **LOW, class `scope`, `internal/batcher/dag.go` `targetFootprint` (diff 004, lines ~422-434):** grouping by shared code counts only a card's targets, never its Uses.
   - G2 says "Cards that touch the same files or packages go together, so the batch reads that code once."
   - Affinity is built only from `cardTargets`, `card.Targets` and `CardTargetDirs`.
   - Two cards that only read (`**Uses:**`) the same file get no affinity, so the "reads that code once" half of the point is only partly built.
   - Evidence: `dag.go` `targetFootprint`, and `bestCandidate`'s affinity loop over `footprints[card]`.

No tool calls made: the inherited context held everything this lens needed.
