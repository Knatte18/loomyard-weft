---
round: 1
focus:
  - "Coverage against the board entry's 'find every place an agent is told to file notes': the diff adds the fragment to the darn writer, Plan-Write, the discussion chair, the sampler, board-tidy and friction reflection, and the rule to board-policy.md. Check the other stencils and skills that tell an agent to file a note, among them darn-fragment-make-change, darn-fragment-make-change-gated, beam-template-intake, shed-template-driver, parent-directive-parent, the orch role docs and the fixer prompts (internal/landingshed/fixerrun.go), and settle which of them the entry licenses and the diff leaves out. The entry also names fixers and landing summaries."
  - "Include mechanics: each stencil that gained {{template \"loom-fragment-no-record-later\"}} must be read by a path that expands a plain include. The diff moves tidy.go and spec.go to stencilstore.ReadForEngine, and the discussion chair comment says a block's own plain includes are not read. Trace how the darn writer, Plan-Write and the sampler stencils are read and rendered, and settle whether the fragment text reaches each prompt or the marker survives or breaks the fill."
  - "Switching tidy.go and spec.go from stencilstore.Read to stencilstore.ReadForEngine: settle whether the engine argument each call passes is the right one and whether any other caller or test of these prompts still reads the stencil without the fragment."
  - "'Keep it stated once and referenced elsewhere': the rule text appears in the fragment, in pattern/PATTERN-test-stand-ins.md, in PATTERN.md and in internal/heddleengine/board-policy.md. Settle whether board-policy.md restating it is needed because that file is not a stencil, and whether the PATTERN.md index line and the background file agree with each other and with the fragment."
  - "PATTERN declarations: confirm the PATTERN.md and pattern/ edits land consistently, and that the index line still follows the file's form for an entry."
  - "Registry and tests: the fragment is embedded in contracts/stencils/stencils.go, registered in entries and listed in markers_test.go. Check that it is wired everywhere the sibling loom-fragment-* entries are, and that the diff adds no test asserting the fragment's static prose."
  - "Commit messages and the change description: check each claim in _lym/landing/summary.md, when present, against the diff, and check the stencil-comment edits for the repository's own comment conventions and for names of tooling in repository documents."
---

Seed focus only; the reviewer still reads the whole range as ordinary diff review.
