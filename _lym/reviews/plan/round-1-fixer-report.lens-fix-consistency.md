```yaml
lens: fix-consistency
outcome: reported
```

**Task:** check the fixer's plan edits through the fix-consistency lens, looking at sibling cards and cross-references.

1. **BLOCKING — card 9 (rig policy paragraph) and card 10 (Intent, Uses, policy step), the F2 fix.**
   - The edit says the rig's server policy must approve `machinename.Name()` for `fabricengine.HubOriginURL`, "since its pairings name those". It also moves card 10 off `farmkit.Peer` and `farmkit.Origin`.
   - The rig's server is not paired with the sender's pairing. `farmRig.serverInput` (`internal/gatecli/farmrun_integration_linux_test.go:340`) builds it with `farmkit.Pairing(...)`, which card 7 makes name `farmkit.Peer` and `farmkit.Origin`. `connect` and `startServer` then start the server with that pairing (lines 353-361).
   - The server admits by its own pairing's `Peer` and `Origin`. A rig policy approving the machine name and the hub origin would therefore refuse the server's pairing, `farmkit.Peer` for `farmkit.Origin`, and every tier1 farm test would fail.
   - The `ProbeFlags` policy already approves exactly `farmkit.Peer` for `farmkit.Origin`, so the rig's servers stay admitted with no card 9 change.
   - The reviewer's F2 premise only holds for the sender's pairing, which `lym gate farm pair` writes. The tier1 rig servers never read that pairing.
   - The new overview text about the rig also says "since its pairings name those". It carries the same error, and card 9's `ImpactSummary` ("server policy") and its `farmRig.startServer` Edit entry do too.
   - **Fix:** revert the card 9 rig-policy paragraph, the `startServer` Edit entry, the `ImpactSummary` addition, card 10's "built from the rig's `machinename.Name()` and `HubOriginURL`" clause, and its "accepting the rig's machine name for the hub's origin" step. Card 10 `Uses` should no longer carry `HubOriginURL`, and the overview's rig sentence goes too. Put `farmkit.Peer` and `farmkit.Origin` back as the policy names. Card 10's `WritePolicy` rewrites must keep naming them.
   - Keep the card 7 to 9 batch decision. It is justified separately, because card 7's `checkServable` refuses the pairings `gatecli` sends before card 9.
   - The reviewer's second F2 clause (the `checkServable` empty-peer refusal) was fixed by the batch note and stays.

2. **LOW — card 5, `doc.go` sentence.** Card 5 says `doc.go` states "the slot count is the peer's cap". Card 7 now reports `Slots` as the smaller of the peer's cap and the farm's slots less other peers' held slots. Reword card 5's `doc.go` line to match.

3. **LOW — card 9, `Uses`.** The rig paragraph names `farmkit.PolicyFile`, and card 9's After already includes card 7, but `Uses` does not list it. This goes away if finding 1's revert is applied.

No other disagreements found:
- The card 1 `PolicyNone` and `farmUser` signature changes agree with card 3.
- The card 7 Edit list, its `seeTheWorktree` entry and the nested-store text agree with each other.
- The overview tier0 budget now includes card 4.
- The card 5 `FieldNames` rows match the wire fields it names.

**Tool calls (1 of 6):**
- Read `serverInput` and `startFarm` in `farmrun_integration_linux_test.go`. My context did not show which pairing the rig's server is started with.

No throwaway repositories created.
