```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: I traced each change in the diff to the Goal points it builds, and each Goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries, so these are the board entry's Goal points:
- **G1:** when the farm refuses a release-gate call only because it lacks the release being signed, run the release gate here.
- **G2:** then let the signed release reach the farm.
- **G3:** every other gate call keeps `gate_host: farm` and never falls back to this machine.

**Per change:**
- **C1, the listener's mark** (`lymnet/farmlisten/state.go` `Farm.AwaitsOwnRelease`; `lymnet/farmlisten/update.go` `awaitsOwnRelease`, the new `markBuildDown` parameter and its three call sites; `lymnet/farmlisten/doc.go`) traces to G1.
- **C2, the route rule** (`lymnet/farmcore/route.go`: `PeerStanding.AwaitsRelease`, `RouteFacts.ReleaseGate`, `awaitsOnlyTheRelease`, `pinned`) traces to G1, and to G3 through its key and every-peer conditions.
- **C3, carrying the mark into the gate call** (`internal/gatecli/farmchoice.go`: `farmRefusal.awaitsRelease` and the `decideRoute` standing with `ReleaseGate`; `internal/gatecli/farmroute.go` `listenerLeaser.Farm`) traces to G1.
- **C4, the printed cause for a farm-host call placed here** (`internal/gatecli/farmchoice.go` `placeTier`, the `RouteHere` case) is forced by C2: a farm-host call can now run here and has to say why.
- **C5, tests** (`lymnet/farmcore/route_test.go` rows, `lymnet/farmlisten/update_test.go` rows, the `internal/gatecli/farm_test.go` block) are forced by C1–C3.
- **C6, docs** (`docs/gate-farm.md`, `internal/gatecli/farmdoc.go`, `tools/deploy/doc.go`) are forced by C2: they describe the new route.

**Per decision:**
- **G1** is built by C1, C2 and C3.
- **G3** is kept by C2's conditions (key equals `gateslot.ReleaseGateKey`, every listed peer `Refused` with `AwaitsRelease`) and checked by the C5 rows.
- **G2** is built by no change.

**Findings**

1. **BLOCKING, class `scope`, location `tools/deploy/main.go:152` (with `lymnet/farmcore/listener.go:124-125`).**
   - **Summary:** no change builds G2. After the release gate runs here, nothing makes the signed release reach the farm. The change leans on the deploy's existing `startListeners` / `replace-listener`, which does nothing in this sequence.
   - **Evidence:**
     - Under farm pin, the gate call starts a new listener of the just-installed build before signing: `internal/gatecli/run.go:253` (`ensureFarmListener`) and `internal/gatecli/farmchoice.go:469` (`startPendingListener`, since `noLocalCandidate()` is true when `farmPinned()`).
     - That listener holds the farm's connection and records `BuildDown` with `AwaitsOwnRelease`.
     - Once the release is signed, `replace-listener` meets a live listener on the installed binary that serves the config, and `ReplaceListener` returns `ReplaceStart` (`lymnet/farmcore/listener.go:124-125`). Per `listener.go:109`, that is "an ordinary start, which starts a listener only when none is live".
     - `startFarmListenerUnderStartLock` then returns nil for that live listener (`internal/gatecli/pair.go`, the `if live { ... return nil }` branch).
     - The release is offered or pushed only from `update`/`report`, which run only on a farm's Hello (`lymnet/farmlisten/channel.go:92`). The farm sends a Hello only when it dials, and it redials only after a lost connection (`lymnet/farmserve/dial.go:170`, `:365`).
     - So the farm keeps its old build until its connection drops, and the record keeps the stale `AwaitsOwnRelease: true` meanwhile.
     - `_lym/landing/summary.md` claims "the deploy signs the release and replaces each hub's listener, as it already did, and the new listener pushes the release to the farm". The code does not bear that out on this path.
   - **Fix:** make G2 hold on this path. For example, have the post-signing step end and restart a listener whose farm the record shows as awaiting its own release, or have the listener re-run `report`/`update` for its held farms once a release appears in the release directory. Then correct the summary's claim.

No other scope findings: every other change traces to G1 or G3 or is forced by one that does.

Tool calls: none. Throwaway repositories created: none.
