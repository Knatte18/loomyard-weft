```yaml
lens: fix-proposal
outcome: reported
```

Findings, fix-proposal lens:

1. **LOW** — `loop.dialAll` in `lymnet/peerservice/discovery.go` (F17, carried out as proposed). Each minute's `refresh` calls `dialAll`. While a round runs, that call now sets `redial` instead of being dropped.
   - **Case:** with seven or more unreachable peers, a round takes more than a minute (10 s `dialBound` each).
   - **Result:** each round ends with `redial` set, so rounds run back to back, with no pause between them, for as long as the peers stay unreachable. Before, the dropped call capped dialling at one round per minute.
   - **Evidence:** `dialAll` sets `l.redial = true` for any caller, including the timer path, and the loop restarts on `redial`. The reviewer's fix asks for a redial only for a `Kick`.

2. **LOW** — `approvePending` (F9, carried out as proposed). A plain yes now keeps every accepted hub the new offer lacks, and the shown text does not mark it as no longer offered.
   - **Case:** the peer deliberately removes this machine from a hub's `gate.farm.peers`.
   - **Result:** each later plain yes re-accepts that hub with its recorded packages, so its port stays pinned and its packages stay in `approvedPackages` and the setup script. Only `--hubs` drops it.
   - **Evidence:** the `heldHubs` default adds every `accepted` origin when `!revoked`, and `approvalText` lists it under "Hubs it may run work for" like any offered hub.

3. **LOW** — `approvalText` with `held` (F9) on a farm-user machine whose offer brings a new key.
   - **Case:** the operator passes `--hubs` naming a held hub that the offer does not list.
   - **Result:** `hubPackages` shows the recorded packages. `Approve` has set `peer.Hubs = nil` for the key change, so it records none, and the text and the record disagree.
   - **Evidence:** `heldHubs` returns `revoked = true`, but `approvalText` still gets `held`, and `record.go` resets `peer.Hubs` before the packages fallback.

4. **LOW** — `closeLinksNotAdmitted(status.Admits)` (F16) is correct against `Status.Admits` (online status ignored), so a peer that merely goes offline keeps its link. That is not a defect. The one gap is that no test covers the new close-on-status-change path.
   - The `status.go:138-147` comment says "online or not", so a flapping peer does not close a link.
   - A test would only be needed if you count this as guarding critical state.

I checked F2, F3, F4, F10, F11, F12, F13, F14, F15, F18, F19, F22 and F23 and found no case where the proposal is wrong or breaks something elsewhere. The F3 pattern still allows names ending in `+`, which `apt-get install` treats as an explicit install, not a removal.

F1 was not carried out, so it is outside this lens.

Tool calls (one read, no throwaway repositories created):
- `grep` of `Status.Admits` in `lymnet/tailnet/status.go`, plus a grep for shipped package names ending in `-`. My context lacked the `Admits` semantics, so I checked whether an offline peer would close a link. The package-name grep returned nothing.
