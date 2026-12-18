```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

Decisions (decision record alone; the record has no `Added after Discussion` entries):
- G1 (`## Goal` → Idea): match a card number with or without its leading zero, so `6-slug` and `06-slug` name the same card (decision-record.md:14).
- G2 (`## Goal` → Seen): the fix applies to cards 1 to 9 in any run (decision-record.md:10).

Changes:
- C1, `internal/burlerengine/roundcheck.go:372-375`: adds the unpadded stem (`unpadded+rest`) to the names `namedByAmendment` tries. Traces to G1 and G2.
- C2, `internal/burlerengine/roundcheck.go:353-357`: the doc comment of `namedByAmendment` now names three spellings. C1 forces this edit, since the old text said "Two spellings".
- C3, `internal/burlerengine/roundcheck_test.go:200`: adds the row `NewBlockingOnAnAmendedCardNamedWithoutItsZeroPaddingPasses`. This is the test C1 forces, and it traces to G1.

Per decision:
- G1 is built by C1, with C2 and C3 forced by it.
- G2 is built by C1. Any padded number from `01` to `09` trims to `1` through `9`, and the trimmed stems stay at least `minAmendmentStemLength` long when the slug has two or more characters.

The goal asks for "with or without its leading zero". C1 matches the unpadded spelling of a padded file. It does not match a padded spelling (`06-slug`) against an unpadded file (`6-slug.md`). The change description says card files are always written zero-padded, and the Seen paragraph describes only that direction. So this is no scope gap: the goal's example `6-slug` / `06-slug` is covered.

Findings: none. Every change traces to a goal point or is forced by one, and every goal point is built.

Tool calls: none.
