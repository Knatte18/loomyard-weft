---
round: 1
focus:
  - "internal/planparser/validate.go, otherAlphabetsHint and checkGlyphMalformed: does the hint name exactly the other rows whose alphabet parses the entry, is each suggested `language:` value one a plan accepts, and is the resulting advice sound for each own-alphabet and other-alphabet pairing?"
  - "internal/planparser/targetdirs.go TargetHolds and plankind.go Plan.ParseMintedID: which plan languages and callers relied on the former C# fallback, and does each behave as D5 asks, including how the parse error flows into the following condition?"
  - "internal/batcher/boundary.go resignTargets and dag.go: with the per-target alphabet filter gone, can any plan reaching the batcher now draw a boundary or graph edge it did not before, and does every path to the batcher validate the plan first?"
  - "internal/planparser/validate.go checkRenameNamespacePair: does the plan.kind() gate cover the same plans as the former alphabet gate, including unrecognized or non-glyph languages and a table other than the shipped one?"
  - "D5 'every branch on a named alphabet other than Go': search non-test code under internal/ and cmd/ for a C# or Python alphabet branch that does not name a quarry constant, such as a comparison with a string or a row's GlyphAlphabet, and for C#-only names or messages left outside the plan kinds and alphabetCodes."
  - "internal/planglyph/alphabetscan_enforcement_test.go: does the scan meet the D5 acceptance criterion (fails on a C# constant reference outside the exempt files, by whatever import form), and do its exemption list and the PATTERN-language-table background agree with the declared PATTERN change?"
  - "D16, internal/lenses/sets/typescript.yaml and config_test.go: is `lens_set: typescript` loaded over the neutral base by a tier0 test, do the lens names match the base's, and is any doc or config comment that lists the available lens sets left stale?"
  - "_lym/landing/summary.md: check each claim against the diff (notably what a validated plan batches as before, and which findings are unchanged) and whether the `## Merge danger` door and blast radius cover every package the diff can break."
---

The scope is the record's `Delivers:` line: D5 and D16, with the declared `PATTERN-language-table` change.
The record's npm and vitest material belongs to other parts of the task.
