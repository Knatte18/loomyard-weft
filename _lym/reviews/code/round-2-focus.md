---
round: 2
focus:
  - "internal/loomcore and internal/loomcli tests: does any test still pin a single loom refusal on its own, rather than through a broad flow test that reaches it? PATTERN-refusal-way-forward forbids one test per refusal in internal/loom* packages."
  - "internal/landingshed/finalize_batch.go bisectBatch, its prefix loop's halt on an unjudged gate (batchGateUnjudged): does a test in the range drive a gate that goes unjudged in the middle of a bisection and assert the leader halts with no member landed?"
  - "internal/loomcli/driftwiring.go replacedDecisionRecord: does the loop run the records-commit-after git check only for the newest replace commit that names the record, as the code at the review base did, and does a failed check on an older commit stay unable to fail the read?"
  - "Tests the range deletes from internal/loomcli (finalize queue, parent push, record-seed resume, driving surface) and internal/runpusher: for each deleted behaviour, does a remaining test at any tier still reach the production read it exercised, and does a Loosened-Check trailer in the range name a measured cause for each loosened check?"
---

Targets the round after a first review that found one BLOCKING and several design and coverage findings.
