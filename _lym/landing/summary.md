# Declare card dependencies with an After field in the plan format

The dag batcher orders cards by the dependencies their refs show.
A dependency no ref expresses, such as one card relying on figures an earlier card measures, got no edge,
so the batcher could place that card in a batch ahead of the card it needs.
This change adds a declared-dependency field to the plan format, plan checks that refuse a wrong or missing declaration,
and makes the batcher and the batch-order check honour declared edges.

Follows up #440.

## What changes

- **Plan format.**
  A card may carry an optional `**After:**` field between `**Uses:**` and `**Intent:**`,
  listing the ids `N-<slug>` of earlier cards whose result it needs, in the `Uses` bullet shape.
  `planparser` parses it into `Card.After` and `Card.HasAfter`.
  The retired `**Depends-on:**` label still draws `card-retired-label`, whose text now points at `**After:**`.
  `loom-plan-spec.md`, `loom-plan-checks-spec.md` and the plan-cards, plan-review and code-review stencils describe the field.
- **Plan checks** (`internal/planparser/cardorder.go`, `internal/loomshed/plancontext.go`):
  - `after-card-unknown`: an entry that spells no card id of the Card Index, a bare number included.
  - `after-card-not-earlier`: an entry naming the card itself or a later card.
  - `card-field-empty` now also fires on an `**After:**` label with no entries.
  - `dependency-undeclared` (blocking, plan gate only, not at dispatch):
    a pending card's `Intent:` names an earlier pending card that its `**After:**` does not list.
    The Intent names a card by its id or by a bare reference such as `card 3`, `cards 2 and 4` or `cards 2–4`,
    including a list wrapped across lines.
    A reference glued to a hyphen, as in `insert-card 3`, names none,
    and a done card never draws the finding, since it is never batched again.
- **Batching.**
  `planparser.DeclaresDependency` reports whether a card's `After` names another card.
  `buildCardGraph` (`internal/batcher/dag.go`) adds an edge for it,
  and `deriveEdges` (`internal/websterengine/sequence.go`) does the same,
  with `backwardEdgeFinding` naming the `After` entry in its finding,
  so `CheckBatchOrder` refuses a batch list that runs a card ahead of a card its `After` names.
- **Card-reference regex.**
  `cardMentionRe` (`internal/planparser/renumber.go`) now takes a range dash only on the line of the number before it,
  so a list bullet such as `- 3 rows` opening the next line no longer extends a reference.
  The renumber verbs read references one line at a time, so their behaviour does not change.
- `checkUsesLaterTarget` moves unchanged from `validate.go` to `cardorder.go`, and the file-length ratchet for `validate.go` drops to match.

## Design decisions

- The declaration is explicit rather than inferred from prose.
  `dependency-undeclared` only catches the case it can detect, an Intent naming an earlier card;
  a dependency neither a ref nor the Intent names stays the plan writer's and the plan reviewer's to declare.
- An `**After:**` entry is the full card id, `N-<slug>`; a bare number is refused.
  `lym loom insert-card` and `remove-card` rewrite `After` ids like every card id.
  An entry naming the card `remove-card` drops stays as written, and `after-card-unknown` refuses it until the entry is dropped.
- When parts are joined into one plan, a part card's bare `card N` that the join renumbered now draws `dependency-undeclared`.
  That reference is stale in the joined Intent, so the finding is intended; its fix is rewording the Intent.

## Check by hand

- Existing plans whose Intents mention an earlier card in passing, such as "unlike card 2", now fail the plan gate until the card is listed under `**After:**` or the Intent is reworded.
  Confirm this strictness is wanted for plans already in flight when this lands.
- The merge-danger door below is one-way because older builds skip the `**After:**` label silently.
  Confirm that reading of the door against the diff.

## Tests

- `TestUndeclaredDependencies` covers ids, bare references, lists, ranges, a list wrapped across lines, a next-line list bullet, declared cards, the card itself and later cards, and a hyphen-glued reference.
- `TestValidate_AfterEntries` and a new `TestValidate_CardFieldEmpty` case cover the entry checks.
- `TestValidatePlan_CardChecks` gains a failing row for an undeclared dependency and passing rows for a declared one and for a done card.
- `TestDAGBatchifier_KeepsDependenciesInOrder` and `TestCheckBatchOrder` each gain a declared-edge case, and a parse test covers the label.

## Merge danger

**Door:** one-way
**Blast radius:** webster

A plan written with `**After:**` is a tracked file.
A build without this change, or this one after a revert, skips the label and its bullets in `parseCardBody`,
so such a plan silently loses its declared order.
A wrong edge breaks run dispatch and resume, since `buildCardGraph` feeds `UnmetDependency` and `CheckBatchOrder` guards partitioning and rebaselining.
