---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/websterengine/rebaseline.go:202
    summary: Rebaseline can now run an edited tail card after a kept card numbered above it that depends on it, because CheckBatchOrder sees only exact-ref edges, and when it does catch one its way forward cannot be followed
    fix: "In rebaselineBatches, after the tail is collected and before batchCards runs, call batcher.UnmetDependency(plan, batch.Cards, tail) for each kept batch (batcher is already imported in this package). When found is true, return fmt.Errorf(\"%w: batch %d card %s now depends on card %s, which runs after it; way forward: restore those cards in the plan, or %s\", ErrRebaselineCardSetChanged, cardNumberInt(runplan.CardID(batch.Cards[0])), runplan.CardID(dependant), runplan.CardID(dependency), freshRestartSteps(stepOrRun(deps.Step))). That mirrors the guard runplan.PendingPartitionKeepingBegun applies at internal/runplan/pending.go:58. Because the check runs before CheckBatchOrder, it also catches the exact-ref kept-to-tail case, whose ErrBatchOrder refusal currently asks for a card reorder the card-set rule refuses. Add one row to TestRebaseline_CardSet in internal/websterengine/rebaseline_test.go: a begun batch {01-json-flag, 03-added} and tail card 02-list-tests, with card 03 given Uses [\"x.go\"] and card 02 Targets [\"x.go\"], expecting ErrRebaselineCardSetChanged and the recorded partition unchanged. Unverified: whether a covers-only edge (card 03 targets a directory that holds card 02's file) needs a real plan dir to resolve RefCovers in that test harness; the exact-ref row needs none."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/implementer-spec.md:38
    summary: The implementer spec still says webster's template names the wide cost profile, but wide is now the dag batchifier
    fix: "Replace the sentence at contracts/specs/implementer-spec.md:38-40 with: Webster's template names `wide` and weaver's names `dag`. Both group cards that touch the same code, out of plan order where no card dependency forbids it. `wide` prices each batch at its position in the session a webster fork inherits, and `dag` prices each one as a cold session that weaver forms from the cards that remain outside a begun batch."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:37
    summary: The change description says a run in flight never regroups and keeps its contiguous batches, but a rebaseline, including the Weave entry's auto-rebaseline, regroups the tail with the profile webster.batch_profile names, now dag
    fix: "Replace the line at _lym/landing/summary.md:37 with: A run records its partition at first init, so a run already in flight keeps its recorded batches; a later rebaseline regroups only the cards outside its begun batches, with the dag batchifier."
---

The diff does what the board entry asks.
The template's `wide` profile now batches with `dag` and keeps its own `orientation` and `batch_growth`, which `dagBatcher.peakOf` applies at each batch's position through `startContext` (`internal/batcher/estimate.go:304`).
Rebaseline now looks up kept cards by id, which is the change the dag batchifier forces.
The id lookup still refuses every case the old positional slice refused, because plan card numbers run consecutively (`internal/planparser/validate.go:244`).
A kept batch cannot shrink or reorder without notice, because it is rebuilt in its recorded order and compared to its record.
Three findings remain, none of them blocking.

### [MEDIUM] Kept card can run before a lower tail card it now depends on

**Location:** `internal/websterengine/rebaseline.go:202`

**Issue:** Before this diff, every tail card came after every kept card, so a tail card could never be a dependency of a kept card.
A kept dag batch such as {01, 03} now leaves tail card 02 below kept card 03.
The only guard is `CheckBatchOrder`, whose edges match only exact refs (`internal/websterengine/sequence.go:139-143`, `refsIntersect` at 159).
The dag graph also links cards through covering refs, member-chain prefixes, and Delete or Rename groups (`internal/batcher/dag.go`, `buildCardGraph`).
So suppose unbegun card 02 is edited to target a file inside kept card 03's target directory.
Rebaseline accepts that edit, and card 02 then runs after card 03.
When the edge is an exact ref, `ErrBatchOrder` does fire.
But its way forward says to reorder the cards, and reordering renumbers a kept card, which the card-set rule refuses.
Its `--fresh` alternative applies only to a run that has not begun a batch.
The weaver path guards the same situation with `batcher.UnmetDependency` (`internal/runplan/pending.go:58`).
No row of `TestRebaseline_CardSet` covers a dependency between a kept card and a tail card below it.
The code-tests lens raised that gap, and it is folded into this finding's fix.

### [MEDIUM] Implementer spec still calls wide the cost profile

**Location:** `contracts/specs/implementer-spec.md:38`

**Issue:** The spec says "Webster's template names the `wide` cost profile".
After this diff, `internal/batcher/template.yaml` sets `wide` to `batchifier: dag`.
The diff updates `docs/overview.md` and both package docs, but leaves this contract spec stale.

### [LOW] Change description says an in-flight run never regroups

**Location:** `_lym/landing/summary.md:37`

**Issue:** The line claims a run never regroups its partition, so a run in flight keeps its contiguous batches.
That is not what the code does.
`rebaselineBatches` regroups every card outside the kept batches with `deps.Active`.
`autoRebaseline` (`internal/websterengine/autorebaseline.go:64`) passes the profile `webster.batch_profile` names, which is now dag.
The kept batches stay contiguous, so no order problem follows, but the claim as written is false.

## Rejected

- The code-correctness lens's LOW finding, that the `ErrBatchOrder` way forward cannot be followed for a kept-to-tail edge, is merged into F1. Its fix runs the `UnmetDependency` refusal first, with a way forward that applies.
- The code-tests lens's MEDIUM finding, the missing kept-to-tail dependency row, is merged into F1's fix, since it covers the same defect.
- The two-way door and `webster` blast radius stand. The diff changes a template default, not what a key means. It changes no record format, and Weaver's `dag` profile keeps its batchifier and coefficients.
- No other code assumes contiguous batches. `MapPartition`, `ExecutionBatches` and `predecessorDigestLine` work by card id or execution position. Batch identities stay unique, because each dag batch opens with the lowest unplaced card.
