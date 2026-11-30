# Record red batch gates, and fit the dag estimate to measured peaks

## Batch gate results

A Webster batch may report `OK` over a failed batch gate when it judges that its cards caused none of the failures.
It was then recorded `done` like a batch whose gate passed,
and a misjudged or intermittent failure that the `webster` gate did not reproduce left no trace in the run's records.

- The batch report gains `batch_gate`: `result` (`passed` or `failed`) and `unrelated`,
  one line per failure the batch judged its cards did not cause.
- The parser refuses an unknown result, an empty `unrelated` entry, `unrelated` on a passed gate,
  and an `OK` report over a failed gate that names no failure.
- The digest carries the field, so it appears in the `record-batch` and `recover-batch` envelopes.
  The next fork's previous-batch line names a red gate's unrelated failures,
  and the Master's progress trail shows the result under each terminal batch that is not `failed`.
- When the Master's run finishes `done` or `stuck` with a `summary.md`,
  and some attempt reported a failed batch gate with unrelated failures,
  the file gains a "Batch gates red on unrelated failures" section.
  A run whose Master dies or times out gets none.
  The section covers every such attempt, including those of failed batches
  and those later replaced by a re-begin or a recovery.
  Earlier red gates are kept in the new `BatchState.EarlierBatchGates`.
- The Webster implementer and Master stencils ask for and read the field.

`batch_gate` is optional in the shared report parser, so reports without it still parse,
and the progress trail shows `not reported`.
The parser therefore cannot catch a report that omits the field over a red gate; only the stencil asks for it.
The Weaver batch template does not ask for it.

Closes #314

## The dag profile's batch estimate

In the tuned Weaver bench run, three of four batches peaked above the 200k context budget
although every estimate was under it.
The estimate started a batch too low, priced a model call at 300 tokens and counted many more calls than were made.
The `dag` weights are refitted to that run:

| Weight | Before | After |
|---|---|---|
| `orientation` | 25000 | 51000 |
| `message_context` | 300 | 6900 |
| `target_messages` | 6 | 0.54 |
| `test_file_messages` | 0.5 | 0 |
| `uses_messages` | 2 | 0 |

The new weights applied to the components that run recorded give:

| Batch | Measured peak | Estimate before | Estimate after |
|---|---|---|---|
| 1 | 295k | 147k | 247k |
| 2 | 266k | 173k | 284k |
| 3 | 287k | 194k | 299k |
| 4 | 181k | 190k | 221k |

Batch 4 is estimated worse than before, and all four are now over budget, so the batcher would split each of them.
The fit rests on four batches of one plan from one run, and these are the same batches it was fitted to.
The `wide` and `cautious` weights are unchanged, since no Webster fork was measured.
Method and limits are in `docs/research/weaver/dag-estimate-calibration-2026-11-30.md`.

## To check by hand

- No run made with the new `dag` weights has been measured.
  Check the batch sizes and context peaks of the next Weaver run against the 200k budget.
- Only the config template's defaults change, and no reinterpretation rewrites existing values.
  A hub whose `batcher.yaml` already holds the old `dag` weights needs them updated by hand.

## Merge danger

**Door:** one-way
**Blast radius:** implementers

Both Webster and Weaver are exposed: they share the report parser, and Weaver batches with the `dag` profile by default.
The report parser rejects unknown fields, so after a revert a report already written with `batch_gate` no longer parses.
