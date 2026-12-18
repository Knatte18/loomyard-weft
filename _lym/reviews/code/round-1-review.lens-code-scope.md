```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record, and each goal point back to the changes that build it.

**Goal points** (`_lym/discussion/decision-record.md:4-6`). The record has no `Added after Discussion` entries.
- **G1.** `CardPackages` keeps a target that one card in the gated set writes and a later card in the set deletes or moves away. Such a target must drop out, for an extensionless file and for a removed Go directory alike. The goal's example is `[edit("x/record#"), deleted("x/record#")]`.
- **G2.** The suggested rule: drop an entry whose directory is missing from disk when a later card's cover or Move source names it, whatever `writtenTo` says.
- **G3.** Before building the rule, check whether a `--card` gate can run before every named card has run.

**Per change:**
- **C1:** `removedByLaterCard`, `refRemovesDir`, the extra condition at the `CardPackages` call site and the `errors`/`io/fs` imports (`internal/planparser/targetdirs.go:7-9, 176, 226-259`). Traces to G1 and G2: the condition is missing on disk plus a removal by a card numbered after the targeting one, and the removal is read from `removedRefs`, which holds covers and Move sources.
- **C2:** the doc comment added to `CardPackages` (`targetdirs.go:144-147`). Forced by C1, since that comment describes the function's drop rules.
- **C3:** the two new rows in `TestCardPackages` (`cardpackages_test.go:111-123`). Forced by C1, as its regression rows: one for the extensionless file plus the moved Go directory, one for the still-on-disk path that is kept.
- **C4:** the line added to `internal/gatecli/doc.go:230`. Forced by C1: that doc describes which packages `--card` picks, and C1 makes it stale.

**Per goal point:**
- **G1:** built by C1, with C3 covering it. I traced the goal's example: `x/record#` is missing on disk, so `CardTargetDirs` keeps `x/record` as its own dir key. `RefScope` reads the deleted self glyph as non-file scope `x/record`, which is equal to that dir key, so the entry is dropped.
- **G2:** built by C1. It follows the suggested rule, keyed on the target's dir and gated on `fs.ErrNotExist`.
- **G3:** no code change carries it, and none is needed, since it is a check that comes before the build. The writer records the check's outcome in `_lym/landing/summary.md:17-21`: a card's Verify can run a `--card` gate before later cards have run, so the rule demands the path be gone from disk. C1 enforces that requirement at `targetdirs.go:229`.

**Findings:** none. Every change traces to G1 or G2 or is forced by C1. Every goal point is either built or, for G3, answered by the check the rule depends on. The diff makes no change the goal does not license.

Tool calls: none.
