# Declare card dependencies with an After field in the plan format

Issue #440 asked that the batcher never place a card in a batch ahead of a card it depends on.
The dag batcher already infers every dependency a card's refs show.
A dependency no ref expresses, such as one card relying on figures an earlier card measures, still drew no edge,
so the batcher could move the dependant into an earlier batch.
This change adds a declared-dependency field to the plan format, checks it, and makes the batchers honour it.

## The `**After:**` field

A card may now carry `**After:**`, in the same bullet shape as `**Uses:**`.
It lists the ids, `N-<slug>`, of the earlier cards whose result the card needs.
`planparser` parses it into `Card.After` and `Card.HasAfter`.
`DeclaresDependency(later, earlier)` reports whether a card lists another.
Card ids are what `insert-card`, `remove-card` and the part join already rewrite, so the entries follow a renumber with no new code.
The retired format-3 `**Depends-on:**` label stays retired, and its finding now points at `**After:**`.

## Checks

- `after-card-unknown`: an entry that spells no card id of the Card Index, such as a misspelt slug or a bare number.
- `after-card-not-earlier`: an entry naming the card itself or a later card, since a plan runs in card-number order.
- `card-field-empty` also covers an `**After:**` label with no entries.
- `dependency-undeclared`, a plan-gate context check in `loomshed`: a pending card's `Intent:` names an earlier card, by its id or as `card N`, `cards 2 and 4` or `cards 2–4`, and its `**After:**` does not list it.
  `planparser.UndeclaredDependencies` does the reading, reusing the card-reference grammar the renumber verbs already use.
  A reference glued to a hyphen, as in `insert-card 3`, names no card.

Each finding names its way forward.
`uses-later-target` moves from `validate.go` into the new `cardorder.go` beside the new checks,
which takes `validate.go` from 1457 to 1425 lines and lowers its file-length ratchet entry to match.

## Batchers

- `batcher`'s dag batcher draws an edge from every card a card's `**After:**` names.
  `UnmetDependency` builds the same graph, so a batch that has already begun is checked by the same rule.
  The identity and cost batchers keep plan order and need no change.
- `websterengine.CheckBatchOrder` derives the same edge.
  It refuses a batch that runs before the batch holding a card it lists, and the finding names both cards.

## Docs

The plan spec, the checks spec, the plan writer's card block and the plan-review rubric describe the field and the checks.
The two code-review rubrics no longer mention the `DependsOn`/`Produces` lists the format never had.

## Design decisions

- The field names cards by id, not by bare number.
  The renumber verbs and the part join already rewrite card ids, and a slug catches an entry that names the wrong card.
- A dependency the checks can detect is one an Intent names: a card naming an earlier card in its prose relies on that card's result.
  A dependency neither the refs nor the prose show stays the plan reviewer's to flag, as the rubric now says.
- `dependency-undeclared` runs at the plan gate alone, not inside `ValidateFormat`.
  A plan approved before this change is not refused at dispatch for an Intent that names an earlier card.
  The `**After:**` entry checks run everywhere, since no existing plan holds the field.
- A declared edge orders cards like a ref-derived edge and does not keep them apart, so both cards may share a batch in plan order.

## Tests

- `TestParsePlan_CardFields` gains a row for the `**After:**` label.
- New `TestValidate_AfterEntries` covers both entry checks, and `TestValidate_CardFieldEmpty` gains an empty `**After:**` subtest.
- New `TestUndeclaredDependencies` covers ids, bare references, lists, ranges, declared cards, later cards and hyphen-glued references.
- `TestValidatePlan_CardChecks` gains a failing and a passing `dependency-undeclared` row, and it already asserts that dispatch does not report the check.
- `TestDAGBatchifier_KeepsDependenciesInOrder` gains a row where only `**After:**` holds a card back.
- `TestCheckBatchOrder` gains a row refusing a batch that runs before a card it lists.

## Merge danger

**Door:** two-way
**Blast radius:** plan
