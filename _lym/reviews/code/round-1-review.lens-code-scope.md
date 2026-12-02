```yaml
lens: code-scope
outcome: reported
```

The code-scope lens: trace each change in the diff to the Goal points it builds, and each Goal point to the changes that build it.

**Goal points** (decision record alone; the record has no `Added after Discussion` entries):
- **G1:** give Webster a batchifier that groups by the `dag` dependency graph and shared code instead of only contiguous batches (the board entry's Idea and Operator view).
- **G2:** keep the `cost` estimator's position terms (`orientation`, `batch_growth`), since a Webster fork inherits Merriam's start and its context grows with position.

**Changes:**
- **C1** — `internal/batcher/template.yaml`: `wide.batchifier` goes from `cost` to `dag` and keeps `wide`'s budget and weights; the `wide`, `cautious` and `dag` line comments are reworded.
  - Traces to G1 (the switch) and G2 (`wide` keeps its own `orientation`/`batch_growth`, and `dagBatcher.peakOf` prices each batch with `startContext(w, base, position)`, at `internal/batcher/estimate.go:304-305`).
- **C2** — `internal/websterengine/rebaseline.go` `rebaselineBatches` looks kept cards up by id and takes the tail as every card no kept batch holds; the doc comments on `rebaselineBatches` and `Rebaseline` change with it.
  - Forced by C1. Under `dag`, a kept batch can hold cards that are not adjacent in the plan, which the old offset slice refused (commit 9c31df21 says so).
- **C3** — `internal/websterengine/rebaseline_test.go`: a new non-adjacent kept-batch row, the inserted-card and reordered-card rows renumbered consecutively, and an added line in the test's doc.
  - Forced by C2.
- **C4** — `internal/batcher/config_test.go` `TestProfileWeights`: the subtest is renamed and pins `wide` to `dag` and `cautious` to `cost`.
  - Forced by C1, since the old assertion that both profiles share one batchifier breaks.
- **C5** — docs and comments that C1 or C2 made stale:
  - `docs/overview.md`, both hunks;
  - `internal/batcher/doc.go` (template profile paragraph, "shared coefficients" line, dag start-growth paragraph);
  - the `NewDAG` doc in `internal/batcher/dag.go`;
  - `internal/websterengine/doc.go` Rebaseline section;
  - the `rebaseline` help text in `internal/webstercli/rebaseline.go`;
  - the `batchCards` doc in `internal/websterengine/partition.go`.
  - Forced by C1 and C2.
- **C6** — commit 734d5aed re-breaks comment lines in `dag.go`, `batcher/doc.go` and `websterengine/doc.go`.
  - Forced: it only reflows C5's own new comment text at sentence boundaries, with no change of content.

**Per Goal point:**
- G1: built by C1, with C2–C6 forced by it.
- G2: built by C1. `wide` keeps its own start coefficients, and the dag batchifier already prices at `before + k` with those terms. No code change was needed.

**Findings:** none.
- Every change traces to G1 or G2, or is an edit a traced change forces.
- Both Goal points are built.
- No change goes beyond the board entry: no new batchifier kind and no new profile; `cautious` and `dag` keep their behaviour and only their comments are reworded.

Outside my lens, for the affected-set lens: `contracts/specs/implementer-spec.md:38` still says "Webster's template names the `wide` cost profile", and the diff leaves it stale.

Tool calls:
1. `git show --stat` and the patch of 734d5aed, because my context had only the combined diff, not which hunks that commit carried, and I needed them to classify C6.

No throwaway repositories created.
