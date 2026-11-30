---
round: 2
focus:
  - "Cards 8, 9 and 11, failure paths against today's code: for each failed action, which error with which type and wrapped text does the verb return after the inverse actions and the workspace regeneration run, and which inverse actions run when the failed action created nothing? Compare internal/fabricengine add.go, checkout.go, clone.go, executor.go and destroy.go."
  - "Card 8: where does addFailAfterWarpHook fire, does AddRule fail and roll back on it, and does AddFailedByTheHookStillRegenerates in verbs_regenerate_integration_test.go still hold? Does the order of AddRule's stops match add.go's order of the records probe error, the not-live stop, the code probe error and the judge error?"
  - "Card 2, the workspace builder seam: under the builder the card's tests install, or none, does every existing test in internal/fabricengine and internal/ideengine that reads, parses or fails a regeneration still test what it asserts, the TestSpawnScenario checks and the beam subtests included? Do the verb tests still read what the verb wrote? What byte shape does markBeamWorkspace need, and does the order and text of a prime settings read failure relative to the hub workspace lock stay as hubworkspace.go has it, or is a change recorded in the decision record?"
  - "Cards 6 and 7: does each rule read the same facts, in the same number and order, as today's loops (pairbranch.go, remoteleftover.go, addparent.go), and can any refusal fire on a fact not yet read?"
  - "Cards 4, 5, 6, 7 and 10: rerun the caller greps the cards name and compare with their targets, and check that each moved rule fits fabriccore's closed import set."
  - "Cards 4, 5, 7, 10 and 11: read each deleted or trimmed test body and its named successor; does the successor assert the same rule?"
  - "Cards 6 and 9, and the test support card 3 moves: which kept tier1 tests assert a rule a new flow table also holds, and does any test helper end up in two packages?"
  - "The overview's 'Files with no decision to move' and 'Stops that name no way forward' claims: read shortnamecommit.go, weftwiring.go, addadoptonly.go and pairparts.go in internal/fabricengine and settle whether any holds a rule or a stop the claims miss."
  - "Card 12: from lymbin.Run's environment handling and the prime pull path, is the binary run isolated from the test process, and does it start any detached child?"
  - "Card 3: rerun its fabriccli import search without a file-name filter; is every hit either a target or assigned to a named later part?"
---

The entries cover the areas the first review raised or left unread.
