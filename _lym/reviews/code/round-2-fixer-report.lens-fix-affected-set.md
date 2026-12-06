```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F1's fix covers every member of its set, the production files under `internal/gatecli` against the 1000-line cap.

No findings.

- F1: `doc.go` is 999 lines, under the cap, with no ratchet entry added. The only other file over 1000 is `tierrun.go` at 1089. It is already in the ratchet at `cmd/lym/filelength_test.go:42` with a ceiling of 1089, so it sits at its ratchet entry and no round-2 change affects it. `run.go` (980) and `scope.go` (968) are under the cap.
- F2: it is a `decision`-class finding, so I did not check it.

Tool calls:
1. `wc -l` on the non-test Go files in `internal/gatecli`, and a grep of the ratchet file for `gatecli`. Context held only `doc.go`'s count, not its siblings' or the ratchet's.
