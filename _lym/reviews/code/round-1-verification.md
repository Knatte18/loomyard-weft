---
round: 1
entries:
  - key: bug-hunt-runs-preamble-not-updated
    status: closed
    finding: F1
    reason: "Commit 1788022c0 keeps status: open and rewrites the outcome in docs/research/bug-hunt-runs.md and the bug-hunt-runs Outcome line in docs/research/README.md to the same text, opening with open; and naming arbiter-attempt-torn-record and decision-record-inplace-write as fixed through an atomic replace."
---
