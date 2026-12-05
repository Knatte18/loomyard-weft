---
round: 2
focus:
  - "internal/notebooklint/changed.go `LintCommitRange` and internal/gitrepo/treereads.go: settle whether the lint reads each changed notebook with the repository's filters applied, the form a checkout gives, so a notebook stored through a clean or smudge filter is judged by its checked-out JSON and not by a raw blob."
  - "internal/notebooklint/notebook.go `parseNotebook`, `holdsOutputs` and `stripOutputs`: settle whether an nbformat 3 notebook, whose cells sit under worksheets, is reported by the lint and refused by the strip with the same error, and the v4 path is unchanged."
  - "internal/loomcli/stripnotebooks.go `RunE` and `StripChanged` in internal/notebooklint/changed.go: settle whether a write failure partway reports the notebooks already rewritten in the verb's output."
  - "internal/notebooklint/changed.go `WayForward` and internal/notebooklint/changed_integration_test.go: settle whether the way forward for a not-JSON finding says to repair the notebook first, and whether the refused-strip subtest would fail if `StripChanged` wrote notebooks inside its read loop."
  - "contracts/specs/shed-recipe-spec.md near line 166, internal/shedrecipe/entries_gate.go near lines 55-57, pattern/PATTERN-gate-slot.md near line 73, internal/heddleengine/store_test.go near line 189 and the Merge danger section of _lym/landing/summary.md: settle whether each text matches the code as the diff leaves it, whether the bullet claims no self-check pairing it lacks, and whether the blast radius covers the heddle entry and the verify gate refusal."
---

Each entry names a site the fixes touch and the question a reviewer settles there.
