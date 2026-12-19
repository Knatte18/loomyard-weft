---
round: 1
focus:
  - "Real deploy sequence, `tools/deploy/main.go` to `lymnet/farmlisten`: when the release gate call reads the farm record, which listener build wrote it, and are BuildDown and AwaitsOwnRelease already set for the just-installed lym? Trace the listener restart, the reconnect, the older-build refusal the goal describes (which record field it lands in) and the waits in `DecideRoute`, to settle whether the reported deadlock is actually broken, including on the first deploy of this change."
  - "`awaitsOwnRelease` in `lymnet/farmlisten/update.go`: in each state that reaches it from `update` and `report` (farm running a newer or equal serial, farm pinning another key or none, farm that refused a release, held release unreadable, trust not Own), is the release the next deploy signs really the one the farm would take, and is that release the farm's only lack?"
  - "Readers and writers of `Farm.BuildDown`, `Down`, `ReleaseDown` and `AwaitsOwnRelease`: can the flag stay true or be carried into a record after its cause has changed, and does the `listenerLeaser.Farm` switch order in `internal/gatecli/farmroute.go` let another refusal cause hide behind it?"
  - "`awaitsOnlyTheRelease` against the answer key's 'every other gate call never falls back to this machine': which peers enter `facts.Peers` (not yet connected, expected to dial, failed, not live), and who besides the deploy can pass the `gateslot.ReleaseGateKey` key? Check the doc wording 'every listed peer' in `farmdoc.go`, `docs/gate-farm.md` and `tools/deploy/doc.go` against the code."
  - "Once `decideRoute` returns RouteHere for a farm-pinned call, does the rest of `placeTier` and the run path in `internal/gatecli` handle a farm-host call running locally (per-tier placement, the retry after a failed lease, the printed cause, dependency and slot handling)?"
  - "Tests: does any test exercise the chain from the listener's record through `listenerLeaser.Farm` to the route for the older-build case, and do the changed cases in `update_test.go` still check what their names say?"
---

Seeded from the goal and the committed diff (one commit, 12 files). The decision record holds only the Goal section, and there is no plan, so the Goal's Problem and Scope text is the answer key.
