---
round: 2
entries:
  - key: toolchain-admission-test-races-farm-hold
    status: closed
    finding: F1
    reason: "967cc7ef0 adds a waitState call in TestRunToolchainAdmission (run_test.go) that polls the state record until Farms holds the farm, before askLease; go vet of ./internal/farmlisten passes."
  - key: hand-written-uvlock-stand-ins
    status: closed
    finding: F2
    reason: "8ff440a30 deletes the hand-written locks and reads a recorded pydantic.uv.lock cut (source named in the README) for the extras row and the tree-sitter-analyzer lock for the SHA-256 test, with wheel URLs rewritten to the httptest server; the two invented pyNM rows are dropped."
---
