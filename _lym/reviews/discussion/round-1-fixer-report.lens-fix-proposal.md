```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged each proposal the fixer carried out as proposed (F1–F9) and found 1 MEDIUM and 2 LOW.

**[MEDIUM] F5's reason for merging the two peer flows separates nothing**
- Changed text: decision-record.md, D4 farm bullet: "share a rig, since each builds `newFarmRig` and both carry `//lym:only finalize`, so they merge into one flow".
- What is wrong: by that test, every live farm test shares a rig, so the reason does not settle this merge in particular.
- `newFarmRig(t)` is also called by:
  - `TestFarmLeaseFlowsOnOneLiveFarm` (`farmrun_integration_linux_test.go:797`)
  - the worktree flow (`:841`)
  - another test at `:558`
  - the .NET fixture run (`farmdotnet_integration_linux_test.go:213`)
  - the Python fixture run (`farmpython_integration_linux_test.go:220`)
- The lease and worktree flows also carry `//lym:only finalize`.
- A merge also puts both flows on one rig instance, which neither test was written for:
  - The own-user steps call `rig.listen`, record the hub in the registry and write the sender record with only `linkRunnerName`.
  - The peer-link steps run `stayWithNoFarm` and `startFarm`, and rewrite "the sender's record or the server's policy in place" (`farmpeerlink_integration_linux_test.go:58`).
- The fix sets no order between the two sets of steps and does not say what state each leaves for the other.
- So the merge is not proven safe; it is left for the card to find out.

**[LOW] "One row per path" in D4 says more than D2 allows**
- Changed text: D4 farm bullet: "`TestFallbacksOverAScriptedFarm` keeps one row per local-attempt path (D2)".
- D2 lets a row go only when a `tier0` row holds its decision and another kept row reaches the same path. It also lists separate ends on the budget re-run path: farm refusal, no verdict, no local slots, local start refused, failed local build.
- Read on its own, D4 lets a card cut the budget path to a single row and lose the order checks on its other ends, which is the loss F1 was raised to stop.
- D4 should say it keeps the rows D2 keeps, not one per path.
- The wording comes from the reviewer's own fix text.

**[LOW] Dropping the farm helper bullet left three lines behind**
- The fix removed D2's "farm decision moves into an unexported pure function in `internal/gatecli/`, in a new file" bullet. These still describe it:
  - support-log.md, Q2: "a farm rule into an unexported pure helper in `internal/gatecli/` (D2)".
  - decision-record.md, Auto-mode assumptions: "D2's split of rule homes between `internal/gatecore/` and `internal/gatecli/`".
  - decision-record.md, Constraints: "`PATTERN-file-length`: a new production file stays within 1000 lines". The only new production file the record planned was the farm helper file, so this line may now cover none.

**Checked and holding**
- F3: `TestChoosePeer` holds `PeerNoneApproved`, `PeerSSHUnmatched` with no match and with two matches, and `PeerUnlisted`, so the narrowed deletion has rows to rest on.
- F2, F4, F6, F7, F8, F9: I built no case where the proposed change is wrong.

Tool calls:
1. I read the `TestChoosePeer` rows in `lymnet/farmcore/peers_test.go` and the `newFarmRig(t)` callers in `internal/gatecli`. My context showed neither the farmcore table rows nor the other callers of the rig builder.

I created no throwaway repository.
