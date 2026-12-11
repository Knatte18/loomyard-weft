---
round: 2
focus:
  - "Card 5 (05-bolt-squash-verb.md) and card 2 (02-squash-fold-rule.md): check whether every outcome decision of Bolt.Squash (skip switches, push or pull failure, divergence abort, nothing to fold, check failure, lease versus other refusal) sits in a fabriccore rule with tier0 coverage, as Bolt.Pull does through fabriccore.BoltPullRule and runRule under PATTERN-fabric-core."
  - "Card 5 and every card that adds fabricengine tests (cards 5 and 8): check the new hubforge builder calls against builderCallCap in internal/fabricengine/builderbudget_test.go, and check that some card lists the cap when the calls pass it."
  - "Card 5's BoltSquashResult: check that it embeds MutationRecord, records the leased push, and has a row in destructiveGuardMutatingResultTypes in cmd/lym/destructiveguard_test.go."
  - "Card 9 (09-pattern-docs-note.md): check every pattern/ background sentence the new squash and reflog expiry falsify (fabric-core execution section, fabric-boundary store housekeeping) and the board note's label count against lym board upsert --help."
---
