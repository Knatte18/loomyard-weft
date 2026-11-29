---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/batcher/dag.go#sharesDependencyRef
    summary: "The dag batchifier finds a dependency only when two cards spell one ref identically. It can therefore move a card into an earlier batch than a card it needs, which breaks the entry's rule that a batch breaks no edge of the card DAG. Two cases: a Create of `internal/a/new.go` and an Edit of `internal/a/new.go#Foo`, or a type glyph and one of its methods, make no edge. A Delete card also moves ahead of an earlier, unrelated-looking Edit card whose code still calls the deleted symbol, which the plan's delete-order check exempts only because plan order runs that earlier card first."
    fix: "In internal/batcher/dag.go, make buildCardGraph's edges cover overlapping refs as well as equal ones. (1) Add one helper, refsOverlap(plan, a, b), that reports true in three cases. The first is the two trimmed refs are equal. The second is both parse with planparser.ParseRef as non-self glyphs in the same Unit, and one's Owner+Name chain is a prefix of the other's; this mirrors columnsOverlap in tools/plandag/graph.go. The third is a path or self-glyph ref and a member glyph give the same file through planparser.RefFile. Use refsOverlap in place of the exact refSet lookups in all three loops of sharesDependencyRef. Pass planparser.CardRefKind each card's own spelling of the ref, since CardRefKind matches by exact string. (2) In buildCardGraph, add an edge from every earlier card to a later card whose TargetGroups hold a planparser.CardTypeDelete or planparser.CardTypeRename group, so no delete or rename runs ahead of a card numbered before it. planglyph's delete-order check (internal/planglyph/deleteorder.go, LaterDeleteReferences) assumes that order. Update the edge list in the Batch doc comment and in internal/batcher/doc.go to match. Add rows to TestDAGBatchifier_KeepsDependenciesInOrder: a Create of a file path followed by an Edit of a member of that file; a type glyph followed by a method glyph of that type; and a Delete card behind an earlier card it shares no ref with. In each, the earlier card does not fit the first batch, and the dependant must still come after it."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/run.go:302
    summary: "Every begin regroups the remaining cards with the dag batchifier, from the current plan and the current file sizes. A re-entry or resume of a stopped batch can therefore get a different first batch. The cause can be a plan-review edit to a card's targets or Uses, which reenter carries forward, or line counts that grew from the stopped attempt's own commits. beginBatch then refuses with reentryWayForward, which tells the operator to put the plan's card set back, though the card set is unchanged."
    fix: "In beginBatch in internal/weaverengine/run.go, find the lowest-numbered non-terminal begun batch (openBatch(st)). If every card id it records is still a card of the plan, keep that recorded batch as the first fresh batch. Batch only the remaining cards outside it with deps.Batcher, telling it one more batch runs ahead (before = len(done)+1), and record the begun batch followed by those fresh batches. Keep the refusal only for a begun batch that names a card the plan no longer holds. runplan.PendingPartition is shared with Webster, so do this in weaverengine, or add a separate runplan helper rather than changing PendingPartition's behaviour. Add a row to TestRun_Reentry in internal/weaverengine/reentry_test.go: a stopped two-card batch, then a plan edit to a later card's Uses that would regroup the cards; the re-entry runs the recorded batch unchanged."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/weaver/weaver-template-batch.md:96
    summary: "The new step 4 line tells the strand to run a card's **Verify:** line itself, as a Bash call. The repository runs a Verify line only through `lym gate card-verify <card id>`, which holds a gate slot and gives an agent the capped call. A Verify line is a `lym gate test --wait` call that only Go may run (internal/gateslot/tiers.go GateCall), and Webster's stencil forbids running the line as the agent's own Bash call."
    fix: "Replace line 96 of contracts/stencils/weaver/weaver-template-batch.md with: When the card carries a `**Verify:**` line, run `lym gate card-verify <card id>` once, as its own foreground Bash call, with the card id its card gate's `--card` names, and fix what it reports; the call runs the line itself, so never run the line as a Bash call of your own. Webster uses the same wording at contracts/stencils/webster/webster-body-implementer.md:82. The stencil's existing exit-75 sentence then covers this call too."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: "The entry asks for three measurements, each before and after on one bench run: start-of-batch context, re-read tokens, and test time per batch. The diff makes none of them. The change description defers them to a follow-up, and no added entry in the record approves that."
    fix: "Leave the code in place and defer this finding to the run's parent, who rules on it. One choice: accept the deferral; the record takes no new entry now, so the parent files the measurements as a board note for a new task. The other choice: run one Weaver bench run of this change on the bench's plan, and add the before and after figures for all three measurements to the change description, each next to the `sonnet[medium]` Weaver row it is compared with."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description names the tooling's own board note, `weaver-tuning-bench`, as where the measurements are filed. A repository change description must not name a board entry or another task."
    fix: "In _lym/landing/summary.md's Design decisions, replace 'They are filed for a follow-up as the note `weaver-tuning-bench`: one Weaver bench run of this change on the bench's plan, compared with the `sonnet[medium]` Weaver row.' with 'They are left for a follow-up: one Weaver bench run of this change on the bench's plan, compared with the `sonnet[medium]` Weaver row.' Keep the rest unchanged, unless the F4 ruling replaces that bullet."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Blast radius line names weaver. The diff also changes code Webster runs: runplan.ParseReport now validates a reads list in every report it parses, including Webster's. The cost-profile validation in internal/batcher/registry.go moved into costParamsFromProfile, which builds Webster's wide profile."
    fix: "In _lym/landing/summary.md's Merge danger section, change the line to '**Blast radius:** implementers' and leave '**Door:** two-way' as it is."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/weaverengine/doc.go:14
    summary: "The package doc says batch numbers need not ascend, and the change description says they no longer ascend through a run. Both are false. Each dag batch opens with the lowest unplaced card (dagBatcher.openingCard), and a batch's cards are sorted, so each batch's first card is numbered above the previous batch's first card."
    fix: "In internal/weaverengine/doc.go:14, write 'A batch may hold cards that are not adjacent in the plan; batch numbers, each its first card's, still ascend, but they skip the cards an earlier batch holds.' In _lym/landing/summary.md's Design decisions, replace 'With non-adjacent cards, batch numbers no longer ascend through a run.' with 'With non-adjacent cards, batch numbers still ascend, but they skip the cards an earlier batch holds.'"
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/websterengine/doc.go:27
    summary: "internal/websterengine/doc.go:27 and internal/websterengine/sequence.go:3 still say a batchifier returns its batches in plan card order. The diff changed the Batcher contract (internal/batcher/batcher.go) so that only a batchifier that groups adjacent cards does, and nothing stops webster.batch_profile from naming dag."
    fix: "In internal/websterengine/doc.go:27, write 'A batchifier returns its batches so no card runs before a card it depends on, and webster runs them in that order and never reorders them.' In internal/websterengine/sequence.go:3, write 'internal/batcher owns grouping and order, and no batch it returns runs before a batch it depends on.'"
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runplan/report.go:127
    summary: "A reads entry is only advice for later batches, but one that lacks path or holds fails the whole report. A batch whose cards are all committed and whose gates all passed then counts as unparseable, climbs the ladder and redoes its work."
    fix: "In validateReportFields in internal/runplan/report.go, stop refusing an incomplete reads entry. Instead, have ParseReport drop each entry whose trimmed path or holds is empty, after validation, and keep the rest. Update the file header and ParseReport doc lines that name Reads among the shape violations. Change TestParseReport_RefusesAReadsEntryLackingAField in internal/runplan/report_test.go to assert that the report parses and that the incomplete entry is gone from Reads."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/journal.go:35
    summary: "JournalEntry writes a read's path, lines and holds into journal.md as they come. A YAML block value spanning several lines can write a line such as '## Batch 05-five, attempt 1'. AppendJournal then reads that as an existing heading and skips the real entry for that batch and attempt."
    fix: "In JournalEntry in internal/weaverengine/journal.go, collapse each of read.Path, read.Lines and read.Holds to one line with strings.Join(strings.Fields(value), \" \") before formatting the bullet. Add a row to TestJournalEntry in internal/weaverengine/journal_test.go whose holds holds a newline followed by '## Batch 05-five, attempt 1', and assert that the bullet renders on one line."
  - id: F11
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/batcher/dag.go:171
    summary: "The entry says cards that touch the same files or packages go together, so the batch reads that code once. targetFootprint scores only a card's targets and target directories. Two cards that both read one file under Uses get no affinity."
    fix: "In targetFootprint in internal/batcher/dag.go, also add a 'file:' key for each card.Uses ref that planparser.RefFile maps to a file, and update its doc comment and the Batch doc comment to say that shared Uses files count. Add a row to TestDAGBatchifier_GroupsCardsThatShareCode in internal/batcher/dag_test.go: cards 1 and 3 both use one file and share no target, and card 3 joins card 1 ahead of an unrelated card 2."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/weaverengine/run_test.go
    summary: "No test checks that endAttempt (internal/weaverengine/record.go) writes the report's reads list into journal.md. TestJournalEntry covers only the renderer, so reverting record.go to pass report.Journal would fail no test."
    fix: "In the run_test.go row that scripts a report journal and reads journal.md back, add a Reads entry to the scripted report, such as {Path: internal/a/a.go, Lines: 1-9, Holds: the entry point}. Assert that journal.md holds the line 'Reads:' followed by the bullet ``internal/a/a.go` lines 1-9: the entry point`."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/batcher/dag_test.go#TestDAGBatchifier_BoundsBatches
    summary: "No row covers a batch that skips one candidate as over budget and then takes a later card that fits. In every row the skipped card is the last that could join, so changing the continue after tooLarge[next] = true in dag.go to a break would fail no row."
    fix: "Add a row to TestDAGBatchifier_BoundsBatches in internal/batcher/dag_test.go with Budget 60, MaxCards 6 and costWeights, and three cards with no shared package: card 1 on internal/a/a.go (20 lines), card 2 on internal/c/c.go (40 lines), card 3 on internal/b/b.go (20 lines). Expect batches {1,3},{2}: 1 with 2 is over 60, and 1 with 3 peaks at 53."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/weaverengine/render_test.go#TestRenderBatchPrompt
    summary: "No row covers citedDecisions dropping a repeated id, keeping the order in which ids are first cited across cards, or skipping an id the record lacks. Only card 2 cites, and only D2."
    fix: "Add a row to TestRenderBatchPrompt in internal/weaverengine/render_test.go. Its edit sets the record path, and its cards cite this way: card 1's Text cites D2 and a missing D7, and card 2's Text cites D2 and then D1. Want the cited-decisions section to read '### D2 — cited' with its body, then '### D1 — uncited' with its body, then the added entry. Deny a second '### D2 — cited'."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/weaverengine/render_test.go#batchTestPlan
    summary: "No row covers usedCardEntries leaving out a card of the batch itself. The batch's cards in batchTestCards carry no Targets, so dropping the inBatch skip would fail no row."
    fix: "In internal/weaverengine/render_test.go, give card 1 of batchTestCards Targets of internal/x/parse.go, and add internal/x/parse.go to card 2's Uses. In CarriesTheSliceOfThePlanAndRecordsItsCardsNeed, deny '- `1 — one — add the parser`' and keep the existing want for card 4's entry."
  - id: F16
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/weaverengine/render_test.go#TestRenderBatchPrompt
    summary: "Two small paths have no test: an existing journal that holds only whitespace renders none, and DecisionTexts with an empty recordPath returns nil."
    fix: "Add a TestRenderBatchPrompt row whose journal file holds only a blank line, and want '### The run journal\\n\\nnone\\n'. Beside MissingRecord in TestDecisionTexts in internal/discussionparser/validate_test.go, assert that DecisionTexts(\"\") returns nil, nil."
---

### [BLOCKING] The dag batchifier misses dependency edges between refs that overlap but are spelled differently

**Location:** internal/batcher/dag.go#sharesDependencyRef

**Issue:** `sharesDependencyRef` and `buildCardGraph` find an edge only when two cards name one ref with the same trimmed string. The entry allows a non-adjacent card in a batch only "as long as it breaks no edge of the card DAG". The repository's own card-DAG tool, `tools/plandag/graph.go` `columnsOverlap`, also counts member glyphs that overlap through their owner chain.

Here is how a dependency slips through. Card 2 creates `internal/a/new.go`, and card 3 edits `internal/a/new.go#Foo`. If card 2 does not fit batch 1, card 3 still joins batch 1 (`bestCandidate`), ahead of the card that creates its file.

The same happens for an undeclared reference. Card 2 edits `p/f.go`, and card 4 deletes a symbol that `f.go` still calls. `LaterDeleteReferences` (`internal/planglyph/deleteorder.go:126-134`, `307-315`) exempts that reference only because a lower-numbered card rewrites it first. That check reports only higher-numbered cards, so the reorder is never caught. The batch gate no longer runs dependent packages, so the break shows up only in a later batch or at the plan-level verify.

### [MEDIUM] A re-entry regroups the stopped batch and is refused with a way forward that does not fit

**Location:** internal/weaverengine/run.go:302

**Issue:** `beginBatch` calls `runplan.PendingPartition`, which regroups every remaining card on each begin. It then refuses when a begun, non-terminal batch's recorded cards differ from `fresh[0]`.

Under identity batching, `fresh[0]` could not differ. The dag groups by targets, Uses, affinity and sizes, so it can. Two things change those inputs between a stop and its re-entry. One is a plan-review edit, which `reenter` carries forward on purpose. The other is the stopped attempt's own commits: `loadCard` counts a Create target once the file exists.

The refusal's way forward, `reentryWayForward`, tells the operator to restore the plan's card set, which never changed.

### [MEDIUM] The batch stencil tells the strand to run a card's Verify line itself

**Location:** contracts/stencils/weaver/weaver-template-batch.md:96

**Issue:** The added line reads: "When the card carries a `**Verify:**` line, run it next as its own foreground Bash call". `lym gate card-verify` (`internal/gatecli/cardverify.go`) exists so that a strand runs the line in a gate slot under the capped call.

A testing Verify line is a `lym gate test --wait` call (`contracts/stencils/loom/loom-block-plan-cards.md:74`), and `--wait` is the form only Go runs (`internal/gateslot/tiers.go`). Webster's stencil words the same step through `lym gate card-verify` and forbids running the line yourself.

### [MEDIUM] The entry's before-and-after measurements are not made

**Location:** _lym/landing/summary.md

**Issue:** Three goal points each ask for a measurement on one bench run:
- start-of-batch context, under `weaver-batch-reads-own-slice`;
- re-read tokens, under `weaver-journal-carries-reads`;
- test time per batch, under `weaver-batch-tests-own-packages`.

The change description says they are not part of this change. The record has no added entry that approves leaving them out, and the description does not present the deferral as a parent correction. Only the parent can accept the deferral, so this is a `decision`.

### [LOW] The change description names a board note

**Location:** _lym/landing/summary.md

**Issue:** "They are filed for a follow-up as the note `weaver-tuning-bench`" names a board entry of the tooling that wrote the change.

### [LOW] The blast radius names less than the diff can break

**Location:** _lym/landing/summary.md

**Issue:** `runplan.ParseReport` and `validateReportFields` are shared with Webster's report readers (`internal/websterengine/recordbatch.go`, `recoverbatch.go`, `reset.go`). The cost profile's validation was moved into `costParamsFromProfile`. Each of these can break Webster too, not Weaver alone.

### [LOW] The claims that batch numbers no longer ascend are false

**Location:** internal/weaverengine/doc.go:14

**Issue:** `openingCard` opens each batch with the lowest unplaced card, and `Batch` sorts a batch's members. So each batch's first card, which names the batch, is numbered above the previous batch's first card. The change description makes the same false claim.

### [LOW] Webster's docs still say every batchifier keeps plan card order

**Location:** internal/websterengine/doc.go:27

**Issue:** The `Batcher` interface doc now promises plan card order only for a batchifier that groups adjacent cards. `internal/websterengine/doc.go:27` and `internal/websterengine/sequence.go:3` still state it for every batchifier.

### [LOW] An incomplete reads entry fails the whole report

**Location:** internal/runplan/report.go:127

**Issue:** `reads` is optional advice for later batches. Refusing the report over one bad entry turns a finished, gate-green attempt into a failure that climbs the ladder.

### [LOW] Multi-line read fields can forge a journal heading

**Location:** internal/weaverengine/journal.go:35

**Issue:** `JournalEntry` writes `Path`, `Lines` and `Holds` verbatim. `AppendJournal` skips an append whose heading already appears in `journal.md`, so a forged heading line drops a real entry.

### [LOW] Shared-code grouping ignores files the cards only read

**Location:** internal/batcher/dag.go:171

**Issue:** `targetFootprint` keys only targets and target directories. The entry's reason for grouping is that a batch reads shared code once, and two cards that read one file under `**Uses:**` never score each other.

### [LOW] The journal's reads wiring has no test

**Location:** internal/weaverengine/run_test.go

**Issue:** `endAttempt` passes `JournalEntry(*report)` to `AppendJournal`. No run, record or re-entry test scripts a report with `Reads` and reads the journal file back.

### [LOW] The skip-and-continue path past an over-budget candidate has no test

**Location:** internal/batcher/dag_test.go#TestDAGBatchifier_BoundsBatches

**Issue:** In every row of `TestDAGBatchifier_BoundsBatches` the over-budget candidate is the last card that could join. A `break` in place of the `continue` would pass.

### [LOW] Cited-decision deduplication and order have no test

**Location:** internal/weaverengine/render_test.go#TestRenderBatchPrompt

**Issue:** The only citing card cites D2 once, so the `cited` set, the first-cited order and the skip of an unknown id are never exercised.

### [LOW] Leaving the batch's own cards out of the used cards has no test

**Location:** internal/weaverengine/render_test.go#batchTestPlan

**Issue:** The batch's own cards carry no `Targets`, so the `inBatch` skip in `usedCardEntries` is never exercised.

### [NIT] A blank journal and an empty record path have no test

**Location:** internal/weaverengine/render_test.go#TestRenderBatchPrompt

**Issue:** `journalText` renders a whitespace-only journal as `none`, and `DecisionTexts("")` returns nil. Neither has a row.

## Rejected

- code-tests' finding 6, no test that a `SizeSource` error is wrapped with the card number: the wrapping is an internal error message that no caller reads or relies on. It is the same wrapping the cost batchifier does. No trust boundary or contract depends on it.
- code-tests' finding 1 was filed as MEDIUM and is kept as LOW (F12): `TestJournalEntry` pins the renderer, and the gap is only the one-line call in `record.go`.
- code-correctness' finding 3 was filed as MEDIUM and is kept as LOW (F9): an agent leaving out one of a three-field schema's required fields is rare, and the parser's strictness matches the report's other fields.
