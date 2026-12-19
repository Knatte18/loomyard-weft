---
round: 2
entries:
  - key: inprocess-ref-write-zero-sha
    status: closed
    finding: F1
    reason: "71985e2c0 adds sha == zeroSHA1 to the opening guard of updateTrackingRefInProcess, so it returns false, nil and moveTrackingRef runs git update-ref -m, which deletes the ref; 2f260ae4f only renames the subtest"
---
