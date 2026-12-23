Fixed the six blocking `rename-tool-missing` failures by recasting each symbol `Rename` pair, the report's second way forward.
Each old symbol is now under `Delete` and its new name under `Create`, on the same card (3, 5 and 7).
Names, card scope and intended test assertions are unchanged.

- Card 3: `TestSeveralSendersShareTheMachinesOnePool` replaces `TestPoolSumsTheApprovedCapsWithACapBelowOneCountingAsOne`.
- Card 5: `AdmitPeerUncovered` replaces `AdmitPeerUnapproved`.
- Card 7: `TestJoinedMachinesLinkAndNoOtherDoes`, `PeerNoneLinked`, `TestLearningAPeerFollowsItsProvenKey`
  and `TestPeerLinkServesOnlyALinkedSendersHub` replace their old names.

Each card's Intent now says that the new name takes over the old body or every use of the old name.
`00-overview.md` lost its `## Rename mechanic` section, since no `Rename` group is left.

`lym loom validate-plan` and `lym loom validate-plan --lens-review` both answer `ok: true`.
The findings left are informational (`create-new-unit`, and `caller-uncovered` on card 3), and I changed nothing for them.
