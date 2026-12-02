Fixed all eight flagged comments in `internal/fabricengine`: `anchorchange.go`, `doc.go`, `handover.go`, `mergeguards.go`, `pushclassified.go` (two), `snapshotread.go` and `snapshotrecords.go`.
Each now breaks at sentence boundaries, with every line under 120 characters.
Committed as `fix: break wrapped and over-long comment lines in fabricengine at sentence boundaries`.

`lym gate test --gate darn-write` ran afterwards: tier1 passed 64 of 64, and the tier0 guards passed 170 of 170.
Nothing was left unfixed.
