# Keep frozen plan text unchanged when a card is inserted or removed

`insert-card` and `remove-card` renumber the cards after the position and rewrite every reference to a moved card.
They did so in done cards and in the overview outside its Card Index too.
`validate-plan` freezes that text once a batch has begun,
so it refused the result as `done-card-edited` and `overview-frame-edited`, and each reference had to be restored by hand.

Both verbs now leave frozen plan text byte for byte as it is:

- the file of each card whose batch is done;
- `00-overview.md` outside its Card Index, once any batch has begun.

Pending cards and the Card Index are renumbered as before.
The success envelope gains `frozen_mentions`, which lists each frozen line whose references still read by the old numbering.
Those lines no longer appear under `rewritten_refs` or `prose_mentions`, since `prose_mentions` asks for a fix by hand.

`runplan.FrozenPlanFiles` derives the frozen files from the run record, with the same reading of a done batch as `DoneCards`.
`planparser.InsertCard` and `RemoveCard` take those names as an argument, so the plan package still knows nothing of run state.

Closes #467

## Design decisions

- **The verbs changed, not the validator.**
  `validate-plan` is untouched, and it still treats a done card and the overview frame as frozen.
  Accepting the renumbering there would mean changing what it protects, where the verbs can simply leave that text alone.
- **A mid-plan insert is still allowed.**
  Refusing it would rule out placing a follow-up card ahead of cards that have not started.
- **Frozen references go stale.**
  A bare `card 4` in a frozen line keeps its old number, and the plan spec now says to read a card id there by its slug.
  A line an earlier call left stale can be missing from `frozen_mentions`, since the list names only lines the call would have changed.
- **Cards of a batch in flight or failed are still rewritten.**
  Only the cards `DoneCards` reads as done are frozen, so `FrozenPlanFiles` leaves these cards out.
  For such a batch only the overview is frozen.

## Tests

- A new test runs both verbs on a plan with a done card and then runs `validate-plan`.
  It checks that neither finding appears and that a pending card and the Card Index follow the new numbers.
- The renumber tests gain frozen rows for insert and remove, and `FrozenPlanFiles` has a table of its own.

## Merge danger

**Door:** two-way
**Blast radius:** plans
