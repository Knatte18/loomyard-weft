---
round: 3
focus:
  - "Cards 2 and 5 of the plan (the squash fold rule and the bolt-squash verb): check that the owed push, the pull and the closing pull are listed by fabriccore's BoltSquashRule as actions, each with a runner registered in fabricengine's runnerRegistry. Check that their results are read from snapshot.Outcomes and not from state a field reader keeps. The rule is PATTERN-fabric-core's action list: one runner per action kind, and a runner keeps no state that a later read copies into the snapshot."
  - "Wherever the plan tells the rule apart a first ActionBoardPull from a closing one, or the owed push from the leased push, read the card's text against the facts and snapshot the rule actually receives. Settle whether the named input does tell them apart, and whether each failed outcome ends the attempt as failed with the right error."
  - "Cards 2 and 5, after the rewrite: check that the card claims about BoltSquashFacts, boltSquashRead and the runEnv (its sync field) still match each other. Check that no card still mentions the removed read flags or errors, and that card 9's pattern text still matches the final action kinds."
---

Round 2 left one open design finding, on how the owed push and the pulls are run. The entries above ask for a fresh reading of the rewritten text. They do not restate any earlier finding.
