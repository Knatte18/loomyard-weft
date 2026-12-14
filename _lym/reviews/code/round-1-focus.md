---
round: 1
focus:
  - "internal/darnengine/spec.go followupNoteSlug: can two distinct task slugs yield the same follow-up slug once cut, or one equal another board entry's slug, and what does the passage's 'a later spawn rewrites the same note' then do to the other entry?"
  - "internal/darnengine/spec.go followupNoteSlug: does the computed slug pass every rule the board applies to a slug, not only its length, for every value DarnInputs.Slug can hold?"
  - "Is there any other place (stencil, skill text, doc, Go code, per-engine variant of darn-fragment-report) that states, derives or looks up the follow-up note's slug as the task slug plus -decisions, and does it still agree with the computed one?"
  - "internal/darnengine importing boardengine for MaxSlugLength: does the repository's rules on package dependencies allow this edge?"
  - "internal/darnengine/spec_test.go TestDarnSpec: do the new cases fail if the cut, the hyphen trim or the followup_slug fill is broken, including at the lengths on either side of the cut threshold?"
---

The answer key holds only the imported issue's goal, which allows either shortening the prescribed slug or capping task slugs.
The diff takes the first route in one commit, so round 1 looks mainly at whether the cut slug stays a usable and unambiguous name for the note.
