---
round: 1
focus:
  - "internal/gatecli farm integration tests (farmattempt, farmmodules, farmroute, farmrun): for each dropped row or subtest, does a surviving test still reach the behavior, as the commit message claims?"
  - "internal/gatecli farm tests: do merged tests (carried-pass into stalled-client, wait-moves into farm status) still check what their names and doc comments state, with no assertion loosened and no Loosened-Check trailer missing?"
  - "internal/loomcli smoke tests (smoke_test, smoke_bootstrapwiring, smoke_driverstrand, smoke_starttail, start_watchdog): do the folded start checks (watchdog spawn, no-attach, no-operator-strand) still assert what they did, and does the died-driver step really reach the read-gate refusal of the dropped run smoke test?"
  - "Deleted test files and helpers: does anything still reference a helper, fixture or import the deletions orphaned, and does the diff touch only test code, as the deletion-only Idea asks?"
  - "Scope: the Idea names gatecli farm tests first, then loomcli, and leaves internal/fabricengine to the Sketch; does the diff stay inside that, with no change to non-test code or other packages?"
---

The decision record holds only the board entry under `## Goal`.
The diff is nine test files, deletion-heavy; the main risk is lost coverage of critical behavior and weakened assertions in merged tests.
