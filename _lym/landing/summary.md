# Bound what an implementer reads before a card's first edit

The Weaver batch prompt (`contracts/stencils/weaver/weaver-template-batch.md`) and the Webster implementer body (`contracts/stencils/webster/webster-body-implementer.md`) told the implementer to read every file a card's target list and `Uses:` list name before editing anything.
A card with a long target or `Uses:` list therefore cost a large read before any work, and a member target pulled in its whole file.

Both stencils now bound the read the same way:

- Before a card's first edit, the implementer reads, in one message, what the card changes:
  each member target's own span, each file target whole, and of a package target the files the change touches.
  A `Create` target that does not exist yet needs no read.
- A `Uses:` entry is read only when an edit needs it, and then only the span the edit needs, never the whole file it lies in.

In the Webster body, the FRESH-READ rule keeps its point that only the implementer's own reads in this batch are current.
It still requires every card file up front, and defers the code reads to step 2's bound.
The `lym quarry resolve` line keeps resolving target and `Uses:` glyphs in one call and now reads only the spans step 2 asks for.

## Design decisions

- The bound is "what the card changes up front, what it uses on demand", not a card size limit at plan time:
  it fixes the read cost for every existing plan without a new plan check or refusal.
- A file target is still read whole, since the card may change any part of it;
  only member targets and `Uses:` entries narrow to spans.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
