---
round: 1
entries:
  - key: unset-leaves-zero-length-layer-file
    status: closed
    finding: F1
    reason: "Commit 15610c039 makes Unset (internal/configengine/set.go:147-153) write SparseBaseHeader for a sparse base file and emptyLayerComment otherwise, never zero bytes, with TestSet rows for both and a TestRereadListenerConfig comment-only machine-file row; the gate passes."
---
