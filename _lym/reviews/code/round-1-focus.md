---
round: 1
focus:
  - "internal/fabricengine/warpclean.go: only fabriclayout.StructuralNeverCommittedDirs is exempted on the code side. Settle which lym-owned entries can appear untracked there when their exclude line is missing (the `_lym` link among them), and whether the goal in the decision record is met for each."
  - "Sibling cleanliness checks on the code side that a run reaches after Preflight (for example internal/verifytree DirtyPaths, internal/landingshed, internal/websterengine/gitwrap.go): settle whether any of them can halt on the same untracked `.lym`, and whether the diff missed it."
  - "internal/fabricengine/warpclean.go: check the exclude pathspec built by exemptPathspec against the actual shapes of `.lym` (directory, link) and root versus subpath anchors, and whether `.lym` directories away from the anchor can occur."
  - "internal/preflight/preflight_integration_test.go, assertCodeSideDotLymIsExempt: settle whether it fails without the production change at both anchors, and whether it leaves the shared fixture as it found it."
  - "Comments and change description (the Clean doc comment, internal/preflight/doc.go, the two commit messages, _lym/landing/summary.md): check their claims about the cause and about what the code side skips against the code."
---
Seed pass: no round has been judged yet.
The decision record holds only the Goal section, so it is the whole answer key and the run has no plan.
