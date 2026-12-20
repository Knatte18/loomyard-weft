---
round: 2
focus:
  - "Coverage of verify steps. The answer key asks the run to merge the parent and verify again when a verify step of its own ends budget-only with BudgetBaselinesBehind set. Check each of these against it: internal/shedrecipe/entries_gate.go (the verify gate), internal/shedrecipe/entries_gatefixer.go (the guard pass), internal/websterengine/verifygate.go, internal/weaverengine/verify.go and strand.go, internal/landingshed/verifygate.go and finalize_batch.go. For each, does it merge before halting, does a parent merge-in already run before its verify, or does a ruling or recorded decision leave it out?"
  - "A parent merge made inside a gate arrival (internal/loomshed/verifygate.go, internal/landingshed/parentmerge.go). Can a conflict-resolution session that mergeresolve starts under the row's name run beside the row's own live writer or fixer session, given shuttle's per-row session rules?"
  - "What the halt says and does after each outcome of that merge: merged with the finding still standing, tree unchanged, refused, failed with an error, and a paused parent lock wait. Is each stated way forward true of the state the run is left in, including pause_after and resume?"
  - "Tests of the merge-then-verify-again flow. Do they drive landingshed.MergeParentIntoWork and the shedrecipe wiring over real state, checked against PATTERN-test-stand-ins, and would they fail if the merge-and-arrive-again branch were broken?"
---

The entries name the areas where round 1 left questions unsettled or where new text is expected from fixes.
