```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix of F13 agrees with its surroundings in `decision-record.md` and `support-log.md`.

**LOW: `support-log.md`, Turn 4, against the emptied `## Open risks` of `decision-record.md`**
- Summary: two Turn 4 dispositions still point at open risks the fix deleted. The ledger twins Q1 and Q7 were updated, but these were not.
- Evidence:
  - The existing-paths 2, board-scope 3 bullet says "fixed; the open risk now names the moved rules and the ratchet refusal, for the parent."
  - The board-scope 1 bullet says "kept as an open risk for the parent, as the lens asks."
  - `## Open risks` now reads "None."
- Weight: Turn 4 is a dated record of the first draft's review, so these lines were true when written. The word "now" in the first is what a reader would trip on. Nothing the parent files from depends on either line.

Checked and in agreement:
- D1's table matches the added entries. A's edge is the arbiter's, and the edges of D, E and F are the parent's. The arbiter's "get no further edge" is superseded by the parent's later entry, and the Rationale says why both stand.
- The Rationale's "run in parallel once A lands, E follows D" and the first Auto-mode assumption still hold, since the new edges are already met once A lands.
- The D1 acceptance criterion matches every row of the table.
- Q1 and Q7 quote the added entries' titles correctly.

Further tool calls: none.
Throwaway repositories created: none.
