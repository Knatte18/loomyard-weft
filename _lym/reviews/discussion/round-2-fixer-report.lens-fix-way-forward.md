```yaml
lens: fix-way-forward
outcome: reported
```

Checked whether the ways forward that the D2 and D6 edits introduced can be carried out from the state they name.

no findings

- **D2, new `TestFarmBar` row:** the row can be reached and can fail.
  - `farmBar` copies the row's `e.peer.Bar` into `RunFacts.Peer` (`internal/gatecli/farmroute.go:210`), and `BarNoPeer` returns `peerCause(e.peer, cfg)` (`internal/gatecli/farmroute.go:222-223`). So a row with `PeerChoice{Bar: PeerUnlisted, Unapproved: [two names]}` reaches the `PeerUnlisted` branch at `internal/gatecli/farmpeer.go:136-138`.
  - That branch prints the key name and `strings.Join(choice.Unapproved, ", ")` together, so one `holds:` substring covers both peers and `gate.farm.peers` (`FarmPeersKey = "farm.peers"`, `internal/gateslot/keynames.go:61`).
  - If `Unapproved` is dropped from the cause, the substring is gone, so the red-first check the card states can be done.
- **D6, the merge card's deletion:** this can be carried out inside the merge card itself.
  - `PeersNoRecordApprovesAreNamed` is a plain `t.Run` literal (`internal/gatecli/farmpeerlink_integration_linux_test.go:166`), so `countSubtestCalls` counts it and deleting it lowers the count by one.
  - `TestChoosePeer`'s row `ApprovedPeersOutsideTheListAreUnlisted` (`lymnet/farmcore/peers_test.go:84-87`) holds its `farmcore` case.
  - The card can add the new `TestFarmBar` row in the same change, and a table row adds nothing to the count. That satisfies D2's condition before the deletion.

Tool calls:
1. One grep/sed call read four things my context lacked: the line in `farmroute.go` where `farmBar` maps `e.peer` into `RunFacts`, the rest of the `TestChoosePeer` rows, the body of `stayWithNoFarm`, and the `FarmPeersKey` constant.

I created no throwaway repositories.
