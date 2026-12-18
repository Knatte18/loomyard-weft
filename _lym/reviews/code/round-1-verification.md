---
round: 1
entries:
  - key: heredoc-shell-runner-outside-opening-line
    status: closed
    finding: F1
    reason: "c394cf453: splitShellSegments runs mayRunShellCode over every segment outside the bodies; the three rows want true, the issue row stays false, cluster.go, doc.go and shellwords.go state the new scope"
---
