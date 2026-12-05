---
round: 1
focus:
  - "internal/gatecli/cardtiers.go: does the selection of higher tiers match the board entry (tier above tier0, test files edited in a scope package, tier declared, not manual, not listed or covered by a listed tier, narrowable to packages)? Check the edge cases: tier detection from tiergate.Require calls versus build tags, and test files deleted or renamed by the change."
  - "internal/gatecli/cardtiers.go and tiers.go: when a package is left to a higher edited tier that covers it, does every package still run in exactly one tier, with no package dropped and none run twice?"
  - "internal/gatecli/scope.go: the move of the vet step's tag-tier helpers into cardtiers.go. Does it keep the behavior unchanged, and does it leave no stale references?"
  - "cmd/lym/filelength_test.go: is the dropped ratchet entry justified because scope.go is now under the length cap, and do the other files the diff grows stay under their caps?"
  - "internal/gatecli/cardtiers_test.go, tiers_test.go, scopes_integration_test.go: do the tests follow the repository's test economy rules (no duplicated coverage, no tautological expected values)? Did any existing assertion in scopes_integration_test.go get loosened?"
  - "internal/gatecli/doc.go: does the doc comment match the new behavior and follow the repository's comment conventions? Does the commit's Root-Cause trailer name the defect the diff fixes?"
  - "Scope against the board entry: it asks to run tier1 for packages whose test files the card edits, or to warn. It also raises the oversized card target list as a related symptom. Does the diff license everything it changes, and is the related symptom left out without harm?"
---

The decision record holds only the board entry under `## Goal`; its other sections are empty.
The review range is one commit.
