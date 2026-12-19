```yaml
lens: fix-claims
outcome: reported
```

I checked every claim the fix added or rewrote against the code at HEAD.

**Findings**

- **LOW**, in D2's peer stay-here bullet, the sentence "Any peer bar other than `PeerChosen` reaches `peerCause` through `farmcore.RunBar`'s `BarNoPeer`."
  - The claim leaves out a condition: it holds only while the farm switch is on.
  - Evidence: `lymnet/farmcore/placement.go` `RunBar` checks `!facts.FarmEnabled` first and returns `BarFarmOff`, before `facts.Peer != PeerChosen` returns `BarNoPeer`.
  - The planned row still works, because `TestFarmBar`'s `on` config sets `Enabled: true`.
  - A qualifier such as "on a hub whose farm switch is on" would make the sentence exact.

**Claims that hold**

- `TestFarmBar` already has a `peer` field and `holds:` matching (`internal/gatecli/farmroute_test.go:84`, `:160-162`).
  - `farmBar` passes `e.peer.Bar` to `RunBar` (`farmroute.go:210`).
  - It sends `BarNoPeer` to `peerCause(e.peer, cfg)` (`farmroute.go:222-223`).
- With `Unapproved` set, the `PeerUnlisted` branch of `peerCause` prints `keyName(FarmPeersKey)`, which is `gate.farm.peers`, followed by the names joined by ", " (`farmpeer.go:136-138`, `gateslot/keynames.go:61`).
  - So a `holds:` want can name both peers and `gate.farm.peers`.
- `farmcore.PeerChoice` has `Bar` and `Unapproved` fields (`lymnet/farmcore/peers_test.go:87`).
- The test-count gate counts top-level tests plus subtest calls, with a table's loop counted once (`internal/testreach/testcounts.go:17-21`).
- The D4 merge adds one to the count: two top-level tests become one top-level test with two `t.Run` literals.
- Each `stayWithNoFarm` subtest is its own literal `t.Run` inside a method that takes `t *testing.T` (`farmpeerlink_integration_linux_test.go:161-181`).
  - The gate counts each one, so deleting one brings the count down by one.

I created no throwaway repositories.

Tool calls:
- One grep, of `farmBar` in `farmroute.go` (how `RunBar` receives the peer bar) and of `keyName` and `FarmPeersKey` (the key name `peerCause` prints). My context showed only the `peerCause` call sites, not `farmBar`'s facts or the key's value.
