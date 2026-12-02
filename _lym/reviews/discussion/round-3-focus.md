---
round: 3
focus:
  - "D4 in decision-record.md: the new `verifytree.Result` field that carries budget findings. Does it stay set when a budget finding stands beside a test, build or other failure, and do the callers that branch on `Unjudged()` branch on a budget-only reading of it?"
  - "Every site that reruns a failed gate result: landing's `rerunTestFailure` (internal/landingshed/verifygate.go), Webster's end-gate rerun (internal/websterengine/verifygate.go) and Weaver's plan-level verify rerun (internal/weaverengine/verify.go). Does the record say how each keeps the first run's budget findings when its rerun passes?"
  - "Webster's and Weaver's whole rerun runs the same command, and a pass writes the verified-tree entry that internal/verifytree/verify.go skips on at the next call. Does the record say what keeps a `lym loom resume` from skipping past the halt on a carried budget finding, and is any verifytree behavior it relies on pinned?"
  - "D2's rule for a package that failed or was killed in the first run, against D3's rule for a re-run in which a test fails. Do the two read consistently?"
  - "The D4 acceptance criterion for a mixed result: does it name each site's assertion and the resume case?"
---

Round 3 reviews the fix to F13 only; the settled remainder of the record is not in scope.
