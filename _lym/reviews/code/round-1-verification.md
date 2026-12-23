---
round: 1
entries:
  - key: guard-pass-leaves-run-tests-on-unrun-list
    status: closed
    finding: F1
    reason: "9be51b78f and d463859c8: NewVerifyGate calls verifytree.DropRunTests on a pass without recordsUnrun, gateslot.WithoutPassedTests removes names passed in the line's exact import path, comments and the integration subtest are updated"
  - key: research-preamble-not-updated
    status: closed
    finding: F2
    reason: "de9227195: the outcome in the retro report's preamble and in docs/research/README.md now opens with `open;` and says proposal 2 is done, with status left open"
---
