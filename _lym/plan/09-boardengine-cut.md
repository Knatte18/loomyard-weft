# Card 9 — boardengine-cut

**Custom:**
- `internal/boardengine#`
- `internal/boardengine/boardtest#`
- `.scratch/test-cut-figures.md`

**After:**
- `1-boardengine-hold-judgement`
- `4-boardengine-sync-flow`
- `5-boardengine-writer-flow`
- `6-boardengine-push-replay-flow`
- `7-boardengine-reconcile-flow`
- `8-boardengine-verb-families`

**Intent:** The one deletion card of `internal/boardengine` and `boardtest`, as the parent's added decisions order: the tests to delete come from the redundancy report, not from this card.
The type is `Custom` because the members it deletes are named by that report at run time, across the package's internal and external test files, so no other label can list them now.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/boardengine,./internal/boardengine/boardtest -out .scratch/test-redundancy-test-cut-board-creel-slack.md`.
   Neither package holds a tier2 test, so the tags stop at tier1.
   The stderr lines `redundancy: <pkg> (<n> tests)` and the report's candidate list are the evidence.
2. Delete every test the report lists as removable whose rule a kept row or flow holds: a pure-rule table of cards 1 to 3, or a flow or family test of cards 4 to 8.
   A test that broke before, or guards lost data or corrupt records or run state, keeps a row of its own (D6).
   `boardtest`'s tier0 concurrency tests stay (D5): `TestConcurrentReadsDuringUpserts` and `TestConcurrentUpsertsDoNotLoseWrites`.
3. Replace the per-concept temp-dir board builders of the external test files, such as `newExpectingBoard`, `newParkBoard` and `newQueueBoard`, with one builder in `internal/boardengine/broadrig_test.go` (D4);
   a builder of the internal test package that no external test can reach stays where it is.
4. Delete the helpers, fixtures and `export_test.go` members nothing uses afterwards (D6, PATTERN-test-only-code).
5. Run the report again with the same command and confirm no kept test lost its only holder.
   When it shows a rule with no holder left, restore the deleted test, or add the rule as a row of a kept table or flow, before this card's commit, and run the report again.

Record under `## Rule map` in `.scratch/test-cut-figures.md` each top-level test, subtest and table case deleted, under the family whose row or flow now holds its rule, and write those rule-map lines into this card's commit message body.
No test here is named by a PATTERN background (D9), and no production code changes.

**ImpactSummary:** Test-only over `internal/boardengine` and `boardtest`: report-listed narrow tests and their unused helpers go; production code and the exported API stay as they are.
