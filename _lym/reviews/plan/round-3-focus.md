---
round: 3
focus:
  - "_lym/plan/11-remeasure-doc.md, the measuring command `lym gate test --wait --tier 1 --all`: does every run on both sides, including the run that writes the git trace2 files, execute the tests, given the green record that carries a passing tier over an unchanged tree (internal/gatecli/doc.go, section `Green record`; the `--no-carry` flag in internal/gatecli/cli.go)?"
  - "_lym/plan/04-anchor-change-flow.md, the TestAnchorChange rows kept because their branch stays an engine read or comparison (reserved segment, restore-failure re-run, empty own marker, the held-lock rows): does each row's assertion fail when its branch is removed? Check the following refusals in internal/fabricengine (anchortarget.go, anchorchange.go: refuseEmptyOwnMarker, refuseUnsettledMoveSource, heldMoveRefusal, AnchorRecoveryRefusal)."
  - "The card that deletes the history row of TestCommittedAnchoredFile as held by TestAnchoredFileFirstParentHistory: does any remaining test call CommittedAnchoredFileHistory, which internal/loomcli/projectrecord.go uses?"
  - "The card that adds a set-aside mutation assertion to TestRemove_Snapshot: does Remove record a `tag_created` mutation on the path that test drives, so the assertion can pass?"
---

The first two entries cover the open findings.
The last two name test claims on the cards that move rules into the core, to be settled against the code.
