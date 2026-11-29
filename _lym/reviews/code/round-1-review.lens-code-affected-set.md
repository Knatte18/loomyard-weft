```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I traced what reads, calls or describes it outside the diff's lines.

**Per change, the affected set and whether the diff covers it**

- **`Batcher.Batch` contract (`internal/batcher/batcher.go:25-27`).** Batches may now come back out of plan card order.
  - Covered: the dag and cost implementations, `batcher/doc.go`, weaver's `doc.go`, and `runplan.PendingPartition`, `MapPartition` and `FindBatch`, which are keyed by first card and are order-agnostic.
  - Not covered: `internal/websterengine/doc.go:27` and `internal/websterengine/sequence.go:3` still say a batchifier returns its batches in plan card order. Nothing stops `webster.batch_profile` from naming `dag`. Finding 2.
- **Registry gains `dag` and shares cost validation (`registry.go`).**
  - Covered: `config_test` `TestNamed` and `TestLoadProfiles`, the batcher `doc.go` validation sentence, and `template.yaml`.
- **Weaver template: ladder and `batch_profile: dag`.**
  - Covered: weaverengine `config_test`, `loomcli/wiring_test.go:164`, `docs/overview.md:1037`, `implementer-spec.md:33-35` and weaverengine `doc.go`.
  - No other fixture or doc names weaver identity or a Haiku ladder; `docs/research/weaver-bench-revised.md` is a measurement report and exempt.
- **`BatchPromptInputs`: `Plan` added, `LastBatch` removed.**
  - Covered: `run.go`, `render_test` and `shuttleparity/producers_test.go:416`.
- **Batch stencil markers and the new reading model.**
  - Covered: `render.go` fills every new marker, and the stencil header lists them.
  - The verify-fix stencil (`weaver-body-verify-fix.md:22-33`) still reads the journal and `00-overview.md`. That is still correct for the fixer, so no finding.
- **Batch stencil step 4, the `**Verify:**` line (`weaver-template-batch.md:104` in the diff).** Not consistent with repo rules. Finding 1.
- **Gate entries: one `batch` call under the `card` key; `batchGateCalls` and `stoppedBatchGatesPass` replaced.**
  - Covered: `resume.go` and `run.go` callers, `run_test`, `reentry_test`, and the `BatchGateSpec` removal from `export_test.go`, which had no remaining caller.
  - `runplan.RenderBatchGate`, `IsLastBatch` and the gate template's `batch` key comment are still Webster's and stay correct.
- **`runplan.Report.Reads` and `ReportRead`.**
  - Covered: `ParseReport` validation, `report_test` and `weaverengine.JournalEntry` via `record.go`.
  - `runplan.Distill` (`digest.go:81`) does not carry reads. That is consistent, because only the journal consumes them.
  - No spec documents the report keys, so there is no doc to update.
- **`discussionparser.DecisionTexts` (new).** Its only caller is `render.go` `citedDecisions`, and the existing id readers are untouched.
- **Declared PATTERN changes.** None are declared, so there is nothing to land.
- **Commit trailers.** There is no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer in the range, so there is nothing to judge.

**Findings**

1. **MEDIUM, design.** `contracts/stencils/weaver/weaver-template-batch.md`, step 4's added line, "When the card carries a `**Verify:**` line, run it next as its own foreground Bash call".
   - It tells the strand to run the card's Verify line raw.
   - The repository runs a Verify line only through `lym gate card-verify &lt;card id&gt;`. That command slots a non-gate line in the hub's gate pool and gives an agent a capped call (`internal/gatecli/cardverify.go:38-46`).
   - Webster's stencil says "run `lym gate card-verify &lt;card id&gt;` ... you never run the line as a Bash call of your own" (`contracts/stencils/webster/webster-body-implementer.md:82`).
   - A Verify line is a `lym gate test --wait` call (`contracts/stencils/loom/loom-block-plan-cards.md:74`). Its `--wait` form is for Go-run calls, not agents (`internal/gateslot/tiers.go:440-455`).
   - Running the line raw therefore bypasses the gate slots (PATTERN-gate-slot) and the agent keep-warm cap (PATTERN-daemon-wakeups).
   - Fix: render or name `lym gate card-verify &lt;card id&gt;`, as Webster does.
2. **LOW, consistency.** `internal/websterengine/doc.go:27` and `internal/websterengine/sequence.go:3`.
   - Both still state that a batchifier returns batches in plan card order.
   - The diff changed the `Batcher` contract to allow non-adjacent, out-of-order batches (`internal/batcher/batcher.go:25-27`).
   - Webster can name the new `dag` profile, since `batcher/keynames.go:28` offers profiles to both implementers and the registry adds no restriction.
   - Fix: narrow those sentences to what Webster relies on. That means either Webster names an adjacent-only profile, or `CheckBatchOrder` asserts dependency order rather than plan order.

**Tool calls**

1. Grepped docs, specs, stencils, PATTERN, gateslot and runplan for stale weaver identity, Haiku, gate and order claims. The context lacked the doc callers.
2. Grepped wider for Haiku, `batch_profile`, overview weaver lines, the websterengine order docs and `predecessorDigestLine`. This checked Webster's order assumption.
3. Listed the weaver stencils, the weavercli help and the marker-list holders. This checked the other stencil and CLI readers.
4. Grepped the shedrecipe and stencilstore marker registries and `runplan.Distill`. This checked the marker validation and the report-digest consumer.
5. Grepped specs and the overview for the report contract and weaver gate wording. This checked docs describing the report and the gate.
