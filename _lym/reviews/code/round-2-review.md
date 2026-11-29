---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md:59
    summary: The entry asks for three before-and-after measurements on one bench run (start-of-batch context, re-read tokens, test time per batch). The diff makes none of them, the change description defers them to a follow-up, and no added entry in the decision record approves the deferral.
    fix: "Leave the code in place and defer this finding to the run's parent, who rules on it. One choice: accept the deferral; the record takes no new entry now, so the parent files the measurements as a board note for a new task. The other choice: run one Weaver bench run of this change on the bench's plan, and add the before and after figures for all three measurements to the change description, each next to the `sonnet[medium]` Weaver row it is compared with."
prior:
  - id: F1
    status: resolved
    answer: refsOverlap in internal/batcher/dag.go now treats equal refs, member chains where one is a prefix of the other, and a path or self glyph that planparser.RefCovers says covers a member as shared. buildCardGraph adds an edge from every earlier card to a Delete or Rename card. KeepsDependenciesInOrder has rows for a Create file against a member of its package, a type against its method, and a delete behind an unrelated card.
  - id: F2
    status: resolved
    answer: beginBatch keeps an open batch through runplan.PendingPartitionKeepingBegun, batches only the cards outside it with before = len(done)+1, and refuses a missing card or a new unmet dependency with begunBatchWayForward. PendingPartition's behaviour for Webster is unchanged; splitDoneCards is the old logic moved into a helper. TestRun_Reentry has the regroup row and pending_test.go reaches both refusals.
  - id: F3
    status: resolved
    answer: Step 4 now runs `lym gate card-verify <card id>` with the card gate's --card id and forbids running the line directly, as webster-body-implementer.md step 5 does. card-verify accepts the N-slug id, and the stencil's exit-75 sentence covers it as a gate call.
  - id: F4
    status: open
    answer: No added entry in the record settles it; carried as F1.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: CitedDecisionsRenderOnceInFirstCitedOrderAndSkipUnknownIDs wants D2's text followed directly by D1's, so a repeated D2 fails it without a separate deny.
  - id: F15
    status: resolved
  - id: F16
    status: resolved
---

### [MEDIUM] Bench measurements the entry asks for are deferred without a recorded ruling

**Location:** `_lym/landing/summary.md:59`

**Issue:** The `weaver-batch-reads-own-slice`, `weaver-journal-carries-reads` and `weaver-batch-tests-own-packages` parts of the amended entry each ask for a before-and-after measurement on one bench run.
The change description says they are left for a follow-up, and the decision record has no `Added after Discussion` entry that accepts that.
This finding carries round 1's F4, which the parent holds.

## Focus verdicts

- **dag edges (`internal/batcher/dag.go`).** A card cannot be placed ahead of a card it depends on.
  Every edge runs from a lower index to a higher one, `openingCard` always finds the lowest unplaced card, and `bestCandidate` admits only cards whose dependencies are placed.
  A batch's members are sorted, so a dependency inside a batch comes before its dependant.
  The path, self glyph and member overlaps go through `planparser.RefCovers`, and in Go a member's unit is its package directory, so a file target covers it.
  `ParsePlan` canonicalizes path-shaped entries into self glyphs, so a file spelled as a path on one card and as a self glyph on another compares equal.
  A Rename card's `Targets` holds both sides of each pair (`internal/planparser/parse.go`), so a later card on the new name gets an edge.
  The edge from every earlier card to a Delete or Rename card meets the order `LaterDeleteReferences` assumes, where an earlier card's Edit region exempts a reference.
  The Batch doc comment, `internal/batcher/doc.go` and the tests match the code.
- **Re-entry (`beginBatch`, `PendingPartitionKeepingBegun`).** The begun batch runs with its recorded cards, profile and estimate.
  The other cards are priced one position later, batch numbers still ascend, and `UnmetDependency` builds its graph over the same card set the batch was formed from, so it refuses nothing without a plan edit.
  Both refusals give a way forward that fits their cause.
  Webster's `PendingPartition` behaves exactly as it did before.
- **Verify line in the Weaver stencil.** It is consistent with `card-verify` and Webster's stencil.
- **Reads entries.** An entry with an empty path or holds is dropped after validation, so the report's outcome does not change.
  `JournalEntry` collapses each field to one line, so no value can write a `## Batch` heading into `journal.md`.
  Webster parses `reads` and ignores it.

## Rejected

- A package self glyph or directory against a file inside it (for example `internal/a#` against `internal/a/a.go#`) makes no dag edge.
  `tools/plandag`'s `columnsOverlap` does not count that pair as an overlap either, so the dag's edges are still a superset of the repository's own card DAG; not raised.
- `PendingPartitionKeepingBegun` refuses a begun card that depends on a card outside the batch.
  It does not refuse a plan edit that makes two cards inside the kept batch a cover or re-sign pair.
  Reaching that case takes a plan edit during a stopped run, and the cost is a failing attempt rather than a wrong order.
  That is below BLOCKING, and an incremental round raises nothing lower.
- `ParseReport` still decodes with `KnownFields(true)`, so a reads entry written as a bare string or with an unknown key fails the whole report.
  That is the same strictness `renames` already has, and F9 asked only for incomplete entries to be dropped; below BLOCKING.
- I ran `lym gate test` on the changed packages (`internal/batcher`, `internal/runplan`, `internal/weaverengine`, `internal/discussionparser`).
  Tier 0 passed 619 of 619.
