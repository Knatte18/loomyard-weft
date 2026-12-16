---
round: 2
exclude_lenses: []
focus:
  - "In `_lym/discussion/decision-record.md`, D4, D5, D7 and `## PATTERN changes`: do the `lymnet` module's test main, tier check, shared test support and farm-server start satisfy PATTERN-test-isolation and PATTERN-test-speed as the record declares them, and do the repository-wide scans over `lymnet/` apply the same counterparts?"
  - "D3 against the declared text of PATTERN-test-stand-ins under `## PATTERN changes`: does the `lymnet` job stand-in fit what that text allows? D4 against D7: do they agree on which third-party versions the module may select?"
  - "D8 and D9: which user sshd runs the `AuthorizedKeysCommand` as, whether a root step or sshd as root ever runs a file the farm user can write, and what bounds the key lines and options the farm user's `lym` can print."
  - "D8 and D9 across existing machines: where the keys mode reads each peer's public key (`PolicyPeer` in `internal/peerengine/policy.go`), which changes raise the setup revision, what a revoke does on a machine whose applied root step predates D8 (`dropAppliedRevokes`), and whether the policy-directory premise matches `renderSetupScript`."
  - "D11 and D12: on a first `lym peer start`, including on a fresh WSL farm before the Windows script has created the farm user, where does an offer's SSH destination come from, which serving mode is recorded and can it change, and what may that run record and start under a strand? Check D15's start of the peer service against the same bound."
  - "D10, D11 and D12: what the discovery port and listener are reachable from (LAN, a node shared in from another tailnet user), given that today's Windows script in `internal/gatecli/farmssh.go` proxies on `0.0.0.0`."
  - "D12 and D13: how pending offers are keyed, capped and expired, what two offers claiming one machine name lead to, whether the pairing code resists a tailnet member grinding its own key, whether expiry can remove a key that an approval or a handed-out token uses (`ensurePeerKey`, `peerKeyFileName`), and what an offer with no release key meets."
  - "D10 and D12: what restarts the peer service and the own-user farm server, including after the drain exit in `internal/farmserve/handoff.go`, and whether each tool behavior the two Decisions rest on states its observed result and where it is pinned."
---

No lens is excluded: each of the four lenses run in round 1 raised at least one finding at MEDIUM or worse.
