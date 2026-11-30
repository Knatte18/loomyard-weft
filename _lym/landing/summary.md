# Refit the dag batch estimate; record red batch gates judged unrelated

Two changes to how implementation batches are sized and recorded.

## The dag profile's estimate matches measured peak context

In the tuned Weaver bench run (`docs/research/weaver-tuning-bench.md`), three of the four batches peaked above the `dag` profile's 200k budget, although every estimate was under it.
The run's state records each batch's estimate components, so the estimate can be set against the peaks it missed.
It left out three things:

- **The start.** It priced a cold session's start at 26.2k. Sessions measured 47k to 53k once their skills and their prompt, plan and run records were loaded.
- **What a call adds.** It priced a message at 300 tokens. A model call added 6.9k on the mean, because the session's own output stays in context.
- **What drives the calls.** It counted 280 to 339 messages a batch, most of them from test files in the target directories. The batches made 19 to 24 calls, and the calls followed the cards' targets.

The `dag` coefficients in `internal/batcher/template.yaml` are refitted against the four measured batches:

| Coefficient | Before | After |
|---|---|---|
| `orientation` | 25000 | 51000 |
| `message_context` | 300 | 6900 |
| `target_messages` | 6 | 0.55 |
| `test_file_messages` | 0.5 | 0 |
| `uses_messages` | 2 | 0 |

The other coefficients keep their values.
Each estimate below applies a profile's coefficients to the components the run recorded:

| Batch | Measured peak | Estimate before | Estimate after |
|---|---|---|---|
| 1 | 295k | 147k | 250k |
| 2 | 266k | 173k | 286k |
| 3 | 287k | 194k | 302k |
| 4 | 181k | 190k | 223k |

The before error ran from −148k to +9k. After the refit it runs from −45k to +42k.
`docs/research/weaver/dag-estimate-calibration-2026-11-30.md` records the fit and its limits.

## A batch gate red on unrelated failures leaves a record

A webster batch may report `OK` over a failed batch gate when it judges that its cards caused none of the failures, which it leaves to the plan-level gate.
Such a batch used to be recorded `done` exactly like one whose gate passed.
If a misjudged or intermittent failure did not reproduce at the plan-level gate, it left no trace in the run's records.

- The batch report (`internal/runplan/report.go`) gains an optional `batch_gate`, with a `result` of `passed` or `failed`.
  Its `unrelated` list holds one line for each failure the batch judged its cards did not cause.
  The parser refuses an `OK` report over a failed gate with no `unrelated` failures listed.
  It also refuses `unrelated` failures on a passed gate, an empty entry and an unknown result.
- `runplan.Distill` carries the result into the digest, so the `record-batch` and `recover-batch` envelopes include it as `batch_gate`.
- The next fork's previous-batch line adds `batch gate=failed unrelated=…` when the gate was red.
  Master's progress trail adds a `batch gate:` line under each terminal batch, showing `passed`, the failed gate's unrelated failures, or `not reported`.
- When the run ends, `summary.md` gains a "Batch gates red on unrelated failures" section that names each such batch and its failures.
  It is added beside the audit-warnings section, so the record does not depend on Master's narrative.
- The implementer stencil asks for `batch_gate` and defines when it may be omitted.
  The Master stencil lists the new digest field and asks for red gates in the summary.

## Design decisions

- The refit covers only the `dag` profile.
  The `wide` and `cautious` profiles keep their coefficients, because the measured run is a Weaver run and no Webster fork was measured.
  A Webster fork also inherits its Master's context, which a cold session does not.
- The refit sets `test_file_messages` and `uses_messages` to 0.
  The batches' calls did not follow test files, and fitting targets and Uses together gave Uses a negative coefficient.
  Batch 1 (three cards in one package) still comes out 45k under its peak.
  The member targets name no file, so the estimate cannot see the code that the batch read.
- `batch_gate` is optional in the shared parser.
  This keeps Weaver reports and reports written before this change parseable.
  Requiring it for webster's `OK` reports would make a report without it fail its batch.
  Instead, a report without it shows `not reported` in the progress trail.
- The run-summary section comes from the recorded digests in Go.
  The issue was that the run summary said nothing about the red gate, and a narrative written by Master alone could omit it again.

## Merge danger

**Door:** two-way
**Blast radius:** webster
