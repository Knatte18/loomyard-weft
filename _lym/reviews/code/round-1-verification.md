---
round: 1
entries:
  - key: darn-spec-test-pins-stencil-prose
    status: closed
    finding: F1
    reason: "Commit 9491a660d changes internal/darnengine/spec_test.go:140 to wantAfterStep4: []string{reportPath, reportIndex}, dropping the `status: open` literal and keeping only the two values Go fills."
---
