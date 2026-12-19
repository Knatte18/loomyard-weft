```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F11 and F12 proposals the fixer carried out in `_lym/discussion/decision-record.md`.

Proposals challenged: F11 (D2, Peer stay-here reasons bullet) and F12 (D6, the count-bound sentences).

1. **LOW.** D2 Peer stay-here reasons, the new rule: "a `stayWithNoFarm` subtest goes only once `TestFarmBar` ... holds a `tier0` row for its peer bar that asserts the values Go fills into the stay cause."
   - **Summary:** The rule covers every peer subtest, but it gives a concrete row only for the not-approved case. The existing `PeerNoneApproved` row does not meet the rule's own bar, so `NoApprovalNamesTheApprovalsAndTheSetupScript` can never go as the text now reads.
   - **Evidence:**
     - The row's want is the static `holds:`lym peer approve &lt;machine&gt;`` (`internal/gatecli/farmroute_test.go`, the second-to-last row of the table).
     - `peerCause`'s `PeerNoneApproved` branch fills in `farmMachinesNamed(cfg)` and `keyName(gateslot.FarmSSHKey)` (`internal/gatecli/farmpeer.go:119-125`).
     - The subtest itself asserts only static text, `"lym peer approve", "lym peer start"` (`internal/gatecli/farmpeerlink_integration_linux_test.go:171-175`). Under D5 that is a wording pin.
     - So the new rule is stricter than what the subtest held, and it is silent on whether this subtest stays or the `PeerNoneApproved` row gains an assertion on the farm machine.
   - The matched-by-none case is fine: the `PeerSSHUnmatched` row with `SSHMatches: 2` asserts a filled-in count on the same branch.

2. **LOW.** D6's new example: "so its card deletes at least one test or subtest it covers, such as a `stayWithNoFarm` subtest that D2 lets go."
   - **Summary:** After F11, D2 lets a `stayWithNoFarm` subtest go only once its `TestFarmBar` row exists. So the example works in the merge card only if that card, or an earlier one, adds the `PeerUnlisted` row, and D6 does not say so.
   - **Evidence:** The new D2 sentence makes the deletion depend on that row. D6 names the subtest as the merge card's offset but states no ordering. A plan writer who follows the example in a merge card placed before the `TestFarmBar` row card breaks D2.

F11's row itself holds up. `peerCause`'s `PeerUnlisted` branch joins `choice.Unapproved` after `gate.farm.peers names` (`farmpeer.go:136-138`), so a `holds:` naming both peers fails if `Unapproved` is dropped: an empty list falls to the "names no machine but this one" branch. F12's "+1" holds: each `t.Run` literal in `stayWithNoFarm` counts once (`internal/testreach/testcounts.go` `countSubtestCalls`), so deleting one subtest lowers the count by one.

Throwaway repositories created: none.

Tool calls:
- Read `internal/gatecli/farmpeerlink_integration_linux_test.go:154-190` and `lymnet/farmcore/peers.go:120-175`, because my context had only the subtests' names and line numbers, not their assertions or how `ChoosePeer` sets each bar.
