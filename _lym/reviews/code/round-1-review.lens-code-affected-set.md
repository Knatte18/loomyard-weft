```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff as the code-affected-set lens, covering what its changes force outside the lines they touch.

**Set per change**
1. **`RelayDeps` gains the required field `PeerDirs`.**
   - Production constructor: `internal/slackcli/wiring.go:383`, which sets it. Covered.
   - Test constructor: `newRelayRun` at `internal/slackengine/relay_test.go:146`, which sets it. Covered.
   - Copies: `other := r.deps` (`relay_test.go:519`) and `holderRun.deps` (`relay.go:212`). Both copy the whole struct, so the field travels with it. Covered.
   - No other composite literal of the type exists.
2. **`newBridgeSender` gains the parameter `peerDirs`.**
   - Callers: `RunRelay` (`relay.go:243`) and `NewBridgeSender` (`export_test.go:55`). Both are updated.
   - `NewBridgeSender` keeps its own signature, so its callers at `bridgeout_test.go:57` and `:64` stand. `SetPeerDirs` still works at `:211`. Covered.
3. **Who reads the user's peer directories moves from `slackengine` to `slackcli`.**
   - The production value is still `netstate.PeerDirs`, so the relay reads the same record. Covered.
   - Docs: `docs/overview.md:420` describes `netstate` without listing its importers, and `internal/slackengine/doc.go` never says where the peer link is read. Neither goes stale.
   - `internal/creelcli/slackbridge.go:42` has its own separate seam and is unaffected.
   - The new `slackcli` to `netstate` import has precedent in other `cli` packages (`peercli`, `gatecli`, `machinecli`, `creelcli`). The search showed no import guard naming the pair.
4. **Renamed row `RelaySettlesAccepted…`.**
   - The old name has no reference in the markdown, YAML, JSON or `doc.go` files I searched, which exclude `_lym`. Covered.
5. **`newRelayRun` cleanup now logs on failure.**
   - It serves every row in `relay_test.go` and the three in `bridgein_test.go` (`:862`, `:885`, `:918`). It only logs, and only after a failure, so no row's assertion depends on it. Covered.
6. **Rules and messages.**
   - The directive declares no PATTERN changes, no stencil is touched, and no `Pattern-Departure:` trailer is present.
   - No `pattern/` text I read or searched describes the relay's source of peer directories, so none needs an edit.
   - `internal/slackengine/relay.go` stays under the 1000-line cap, at 774 lines.

**Findings:** none.

Outside this lens: the commit's `Root-Cause:` trailer names the peer-directory seam, which the board entry says does not explain the failure. That is for the handler to judge.

**Tool calls (1)**
- One search over docs, `doc.go` files and guard tests for `netstate`, `PeerDirs`, the old row name and `slackengine`, plus peer-link mentions in `docs/overview.md` and `docs/security.md`. My context held only the Go uses of the symbols, not the docs or the `cmd/lym` guard entries.

No throwaway repository was created.
