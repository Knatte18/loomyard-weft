---
round: 1
focus:
  - "Rename completeness: grep the whole tree (code, stencils, specs, docs, testdata, plugins/ly/skills) for the old row name `Webster` used as a row or state name; settle which remaining hits are the implementer's own name and which are stale row references."
  - "`internal/reportengine/timingspans.go` and its test: a landed run's history row named `Webster` still maps to the implementer phase while the new `Weave` row does too; settle that no history or status-file reader breaks on either name."
  - "Display of the implementer beside the row (`internal/loomcli/wiring.go`, `internal/weaverengine/active.go`, the batten overview): settle that the status text is display only, that the producer read returns the row alone, and that a failed or absent implementer lookup degrades safely."
  - "Scope against the amended record: the diff must move no config file or key, add no refusal of `tapestry.yaml` or `loom.discussion`, and name no hand moves; settle that `internal/loomengine/tapestry.yaml` changes only what the row rename needs."
  - "Root-Cause trailer on the display commit: settle whether it names the defect the diff removes."
  - "Test economy in the many edited test files and the new `timing_test.go` and wiring tests: settle whether the added tests are broad or per-case, and whether any renamed test lost an assertion."
  - "Glossary and doc changes (`docs/reference/weaving-glossary.md`, lym's glossary, `plugins/ly/skills/board/SKILL.md`): settle that they carry the row's term and name no tooling."
---

Seeded from the decision record's Goal and the narrowed-scope entry; the range holds a rename commit and a display commit.
