---
round: 2
focus:
  - "internal/gatecli/scope.go (goPackagesScope, computeScope's explicit-targets branch) and internal/loomshed/verifygate.go (recordUnrunTests): for a --gate key of scope own, does each passing call name every changed test it leaves unrun, and when can it remove or shrink the record the review reads? Check the narrow call, a tree-scoped call with appended targets (internal/loomcore/treescope.go), a gate.risk.high_paths match, a whole fold, and a whole-green ancestor base inside the branch."
  - "Do internal/gatecli/doc.go, internal/gatecli/stepsdoc.go, internal/gateslot/template.yaml and the change description state the unrun-test naming and its bounds as the code behaves?"
  - "internal/shedrecipe (reviewRubricNotes, entries_gate.go, TestBurlerReviewEntry_RubricStencil): does a test fail if the unrun-tests note is no longer filled from the verify directory's record?"
  - "cmd/lym/testonlycode_linux_test.go names the darn-guards key, and internal/gatecore/marked.go (PartitionOnlyTests) refuses a marker naming an undeclared key: what happens in a hub of this repository whose gate.gates lacks darn-guards, and is that bound stated or removed (pattern/PATTERN-test-only-code.md, internal/gateslot/template.yaml)?"
---
