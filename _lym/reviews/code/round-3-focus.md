---
round: 3
focus:
  - "Does internal/driftengine/verify.go now sit at or under its entry in fileLengthRatchet in cmd/lym/filelength_test.go, with that entry equal to the file's line count and no higher than 1374, the value it held before the seam checks and the left-out list pushed the file to 1384?"
  - "Was the guard's halt wording (the changedSince method on DriftVerify) moved into internal/driftengine/verifywindow.go unchanged in behaviour, with verifywindow.go's imports and file header matching what it now holds and verify.go left with no unused import?"
---

The open key is the file-length ratchet on `verify.go`; the entries ask the reviewer to check the move that addresses it, not the logic around it.
