```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff (4be378072) to the decisions that ask for it, code-scope lens.

**Decisions.** The answer key is a decision record alone, with no `Added after Discussion` entries. Its goal points are the two under `## Idea`:
- **G1:** hand the peer directories to the relay in `RelayDeps`, so the test reads none of the machine's own.
- **G2:** on a new failure, keep its text; the relay logs a failed round as `bridge-send`.

**Per change**

| Change | Traces to |
|---|---|
| `RelayDeps.PeerDirs`, the `newBridgeSender` parameter and its comment, the call in `RunRelay`, and the dropped `netstate` import (`relay.go:53-54,243`, `bridgeout.go:57-64`) | G1 |
| `PeerDirs: netstate.PeerDirs` in `runRelay` (`internal/slackcli/wiring.go:399`) | Forced by G1. It keeps the production source. |
| `NewBridgeSender` passes the empty peer link through the constructor, and its comment is shortened (`export_test.go:52-58`) | Forced by G1, through the changed signature |
| `relayRun.peerDirs`, a temporary directory per run (`relay_test.go:124-125,143,161`) | G1, "the test reads none of the machine's own" |
| The bridge-send row records a mail link to `kiel`, adds a carried message, checks that no `Report` was made, and is renamed (`bridgeout_test.go:752-782`) | G1. It is the test of the new seam, folded into the existing row, and the rename follows the added check. |
| `hasReturned`, `logRun` and the cleanup that logs on failure (`relay_test.go:168-200`) | G2. It prints the relay log, which holds the `bridge-send` line. It covers every relay row because it sits in the shared fixture, and the early-return flag is part of the same failure text. |

**Per decision**
- **G1:** built by the first five changes.
- **G2:** built by the last change.

No change is without a decision, and no decision is unbuilt.

**Findings:** none.

Outside my lens: the `Root-Cause:` trailer names the peer link read, which the record says does not explain the 2026-12-16 failure. I leave that to the handler.

Tool calls: none. Throwaway repositories created: none.
