# Card 13 — farmcore-move

**Rename:**
- `internal/farmcore/attempt.go` -> `lymnet/farmcore/attempt.go`
- `internal/farmcore/attempt_test.go` -> `lymnet/farmcore/attempt_test.go`
- `internal/farmcore/doc.go` -> `lymnet/farmcore/doc.go`
- `internal/farmcore/listener.go` -> `lymnet/farmcore/listener.go`
- `internal/farmcore/listener_test.go` -> `lymnet/farmcore/listener_test.go`
- `internal/farmcore/peers.go` -> `lymnet/farmcore/peers.go`
- `internal/farmcore/peers_test.go` -> `lymnet/farmcore/peers_test.go`
- `internal/farmcore/placement.go` -> `lymnet/farmcore/placement.go`
- `internal/farmcore/placement_test.go` -> `lymnet/farmcore/placement_test.go`
- `internal/farmcore/route.go` -> `lymnet/farmcore/route.go`
- `internal/farmcore/route_test.go` -> `lymnet/farmcore/route_test.go`
- `internal/farmcore/testmain_test.go` -> `lymnet/farmcore/testmain_test.go`

**Edit:**
- `internal/farmserve#`
- `internal/gatecli#`
- `internal/gateslot#`
- `internal/peercli#`
- `internal/peerengine#`
- `docs/overview.md`
- `pattern/PATTERN-leaf-packages.md`

**After:**
- `4-module-test-main`

**Intent:** Move the farm's pure decisions into the module, with `git mv`, and point every importer at `github.com/Knatte18/lymnet/farmcore`.

The package imports the standard library alone, so only its tests change:
`tiergate.Require` becomes `tiercheck.Require`, and its `TestMain` calls `testmain.Main`.
The API, the file comments and the test rows stay as they are.
In the five listed packages only import lines change, in production and test files alike;
`grep -rln '"github.com/Knatte18/loomyard/internal/farmcore"' --include=*.go .` finds them and finds none afterwards.

`docs/overview.md`'s package tree lists the package at `lymnet/farmcore/`, under a new line for `lymnet/` that says what the module is.
The section of `pattern/PATTERN-leaf-packages.md` takes the new path as its heading; its import rule stays true.

The existing tests cover the move; they stay `tier0` and add no time.

**ImpactSummary:** Import lines of five lym packages; no signature or behavior changes.
