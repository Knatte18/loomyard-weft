---
round: 2
focus:
  - "internal/batcher/dag.go (buildCardGraph, sharesDependencyRef): can the dag batchifier place a card ahead of one it depends on? Check refs that overlap without being spelled alike (a file path or self glyph against a member of that file, a type glyph against its methods), and Delete or Rename cards against the order internal/planglyph/deleteorder.go assumes. Check that any edge rule keeps the graph acyclic and matches the Batch doc comment, internal/batcher/doc.go and the tests."
  - "internal/weaverengine/run.go (beginBatch) with internal/runplan.PendingPartition: when a stopped batch is re-entered or resumed after a plan edit or after its own commits changed file sizes, which cards run, and is any refusal's way forward right for its cause? Check batch numbering, batch bounds and dependency order in that path, and that Webster's use of PendingPartition keeps its behaviour."
  - "contracts/stencils/weaver/weaver-template-batch.md, the step that handles a card's **Verify:** line: does it have the strand run the line the way the repository runs Verify lines (lym gate card-verify, internal/gatecli/cardverify.go), consistent with contracts/stencils/webster/webster-body-implementer.md and the stencil's own exit-code sentences?"
  - "internal/runplan/report.go (ParseReport, validateReportFields) and internal/weaverengine/journal.go (JournalEntry): what does an incomplete or multi-line reads entry do to the report outcome and to journal.md, for Weaver's and Webster's report readers alike?"
---
