---
round: 2
entries:
  - key: verify-go-past-file-length-ratchet
    status: closed
    finding: F1
    reason: "f6b345acd moves changedSince unchanged into internal/driftengine/verifywindow.go (slices and strings imported, header extended), cutting verify.go to 1319 lines with its ratchet entry lowered to 1319; go vet ./internal/driftengine passes and TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet passes"
---
