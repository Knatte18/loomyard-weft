```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point in the decision record, and each goal point to the changes that build it.

**Decisions.** The answer key is a decision record alone: three goal points under `## Goal`, and no `Added after Discussion` entries.
- **G1 (#440):** the batcher never places a card in a batch ahead of the cards it depends on. It either infers the dependency, or the plan check rejects a card whose dependencies are not declared.
- **G2 (#439):** a card that names a code symbol does not stop the estimate. The estimator resolves the symbol, skips it, or reports a card defect, instead of failing in `open`.
- **G3 (#439):** the stop text keeps the OS error whole.

**Per change:**
- **C1** traces to G2. `planparser.UnparsedGlyph` (`glyphref.go:38-49`), the `gateUnparsedGlyph` ledger entry (`shape.go:98-100, 214-219`) and the `RefFile` early return (`targetdirs.go:158-167`). The estimator now skips the ref.
- **C2** traces to G1. `buildCardGraph` gains an edge for an unparsed ref (`dag.go:205-217`), through the new `namesUnparsedGlyph` (`dag.go:255-260`). The `Batch` doc (`dag.go:47-48`) and the `doc.go` lines (`doc.go:97-100`) describe the new edge, so C2 forces them.
- **C3** traces to G3. `clipBytes` now cuts head and tail around the middle (`run.go:781-797`).
- **C4** is forced by C1. The `doc.go` line on the estimate (`doc.go:49`) says a ref that names no file adds no read.
- **C5** is forced by C1, C2 and C3: the test rows in `targetdirs_test.go`, `dag_test.go`, `estimate_test.go` and `run_test.go`.
- **C6** is forced by C1. Commit a9265f935 sends the shape decision through the ledger, as PATTERN-sole-parsers requires.
- No change traces to nothing, so there is no unrequested scope.

**Per decision:**
- G1: built by C2, but only in part (see F1).
- G2: built by C1.
- G3: built by C3.

**Findings**

**F1. MEDIUM, scope. G1 is built only for dependencies that an unparsed glyph ref signals.**
- Location: `internal/batcher/dag.go:217`.
- G1 asks that a card never land in a batch ahead of its dependencies. The new edge fires only when either card names a glyph-shaped ref that the plan's language cannot parse (`dag.go:208`, `dag.go:217`).
- Neither cards' refs nor the plan check express any other dependency. Under `none`, that is a card whose refs are all plain paths and share no path with the cards it builds on. Under any language, it is two cards whose refs do not overlap.
- Neither alternative G1 names is built for that case. The batcher does not infer such a dependency, and the plan check does not reject it.
- The change description admits the gap: its design decision reads "A dependency the cards' refs do not show at all, with no ref the two cards share, stays invisible to the batcher" (`_lym/landing/summary.md:42-43`).
- Nothing in the record or the range shows that card 7 of `temperature-radial-columns` named an unparsed glyph. The issue body (#440) gives only the stop text, not card 7's refs. So it is unproven that the diff closes the reported case.
- The second branch, a plan check for undeclared dependencies, needs a field the plan format lacks (`summary.md:43`). Choosing it, or accepting the gap, may be a call for the parent rather than for the fixer.
- Evidence: `_lym/discussion/decision-record.md:21-22`, `internal/batcher/dag.go:205-217`, `_lym/landing/summary.md:42-43`.
- Fix: make the ordering hold for the reported shape, or show from the original plan that card 7's refs reach the new edge. Failing both, defer to the parent: it can accept the gap or file the declared-dependency check as a board note.

I used no tool calls and created no throwaway repository.
