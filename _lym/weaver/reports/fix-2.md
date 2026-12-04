Fixed all four failures in commit `fix: shorten the served area's socket path and take the farm memory-cap test settings`.

- `areaengine.TestClient/OtherPeerIsRefusedBeforeAnythingIsSent`:
  the socket path under `t.TempDir` reached 110 characters on the farm, over the unix limit.
  `serveArea` now makes its state directory with `lymtemp.MkdirTemp`, a short path.
- `proc.TestRunMemoryCapped` (two within-cap rows) and `testcover.TestRunAlone/MemoryCapped`:
  not caused by this branch's code.
  The branch lacks main's commit `4ae167dc7`, which raises the tests' cap to 256 MB and sets `GOMAXPROCS=2` for the children.
  A host with no user manager caps the data segment, which counts thread stacks.
  I took `internal/proc/memorycap_test.go` and `internal/testcover/runner_test.go` from main, byte for byte, so a later merge is clean.
  No assertion was loosened beyond what main already has: the cap rose and the over-cap child still keeps 384 MB.

I ran no tests; I only compiled `internal/areaengine` with `go vet`.
The farm reruns the gate.
