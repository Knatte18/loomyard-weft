---
round: 2
entries:
  - key: config-keys-named-without-module
    status: closed
    finding: F12
    reason: "Commit 12155d6c8 names all six refitted keys as batcher.profiles.dag.weights.<key> in the calibration doc's fit section, and orientation and message_context likewise in internal/batcher/doc.go; the names match template.yaml and the batcher module registration."
---
