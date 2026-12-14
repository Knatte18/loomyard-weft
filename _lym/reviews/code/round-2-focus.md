---
round: 2
focus:
  - "internal/darnengine/spec.go#followupNoteSlug cuts a task slug so that the slug plus `-decisions` fits boardengine.MaxSlugLength. Can two different task slugs get the same note slug, or a task slug get itself as its note slug? Does a slug that already fits keep its uncut form?"
  - "In the same function, where can the cut land: inside a multibyte rune, or just after a hyphen? Is every slug it returns valid UTF-8 and within the board's slug rules?"
  - "Do the followupNoteSlug doc comment, the internal/darnengine/doc.go sentence about the note slug, the expected values in internal/darnengine/spec_test.go and _lym/landing/summary.md (its Design decisions and Open risks) all state the same rule the code implements?"
---
