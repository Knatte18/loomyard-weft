```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Task: check the F4 to F7 change set for stale siblings and set members the fix did not cover.

- **F4 (`UserID` set):** every other `tailnet.Status` or `tailnet.Node` construction passes a non-zero `UserID`. That covers `lymnet/peerservice/discovery_test.go` (the `node(7, …)` rows), `lymnet/farmserve/peerservice.go:236` (`UserID: 1`) and the recorded status. The zero-`UserID` guards break none of them.
- **F5 (Debian package pattern):** `internal/langtable/machine.go:59` and `lymnet/peerengine/offer.go:50` now hold the identical pattern. No other copy exists in `.go`, `.md` or `.yaml` files.
- **F6 (`BuildOffer`/`MakeOffer` callers):**
  - `internal/peercli/approve.go:52` passes no hubs, so a bad package name cannot reach it.
  - `internal/peercli/verbs.go:174` and `lymnet/testkit/farmkit/peers.go:152` call `MakeOffer`, whose behaviour is unchanged apart from the key and mark step.
  - `lymnet/peerservice/exchange.go:217` is the one site the fix filters.
- **F7 (`unmarkKey`):** it stays in use at `lymnet/peerengine/record.go:278` (Approve), so keeping it is consistent. `MakeOffer` was the only site with the key-creation window.
- **Docs:** I found no text in `lymnet/peerservice/doc.go`, `pattern/PATTERN-peer-join.md` or `docs/` that the changes falsify.

Throwaway repositories created: none.

Calls (3 batches, 4 greps and a 13-line `sed`; I reran the finding sets F4 to F6 and cross-referenced F7 from the context's `unmarkKey` grep, so none was left unchecked):
- `grep` for `tailnet.Node{`/`tailnet.Status{` outside `lymnet/tailnet/status_test.go`: my context lacked the other constructions that could carry a zero `UserID` (F4).
- `grep` for the Debian package pattern and for callers of `BuildOffer`/`MakeOffer` outside tests: my context lacked other pattern copies and callers (F5, F6).
- `grep` for `UserID` and own-user mentions in `.md` files and in `status.go`: my context lacked docs that might state the old behaviour (F4).
- `sed` of `lymnet/peerservice/discovery_test.go` lines 345 to 356, and `grep` of `Packages` in `lymnet/peerservice/doc.go` and `pattern/PATTERN-peer-join.md`: my context lacked the `Status` built at line 347 and any doc text on packages (F4, F6).
