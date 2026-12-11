---
round: 1
focus:
  - "internal/landingshed/finalize.go and verifygate.go: does Finalize now narrow tiers 1 and 2 to the task diff from its merge base plus dependents, as tier 0 was, while still forcing a whole run on beam landing, high-risk path and untrusted file?"
  - "internal/landingshed/verifygate.go and verifygate_integration_test.go: the diff removes much code and test (44 and 57 lines); do the remaining tests still cover the parent-commits case and every whole-run refusal they claimed to?"
  - "Scope against the decision record: the record narrows tiers only and leaves Describe alone; does the diff touch Describe or the darn recipe, and are the gatecli/gatecore scope removals and dobbyengine/beamcli changes part of this ask?"
  - "Whole tree on a schedule: does the diff add or keep a mechanism that runs the whole tree on a schedule, in gateslot/tiers.go, template.yaml and PATTERN-gate-slot.md, and do the code, docs and pattern agree?"
  - "Deleted code in gatecore/scope.go, gatecli/scope.go and verifytree: are all call sites and docs (doc.go files, PATTERN files, research study) updated, with no dangling references?"
  - "cmd/lym/filelength_test.go change: is a file-length cap raised or loosened, and does the finalize.go change fit the repository's rule?"
---

Seed focus for round 1. Entries name where to look only.
