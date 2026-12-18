Fixed `TestJobTexts_JobPhraseOnlyInItsOwner`.

`gatefix-body-card.md` restated the gate-fixer commit-subject rule, which `gatefix-fragment-commit-rules` owns.
I reworded the line to "Commit it as its own commit with a `fix: <summary>` subject."
The card-specific staging rules stay.

`lym gate test --gate darn-write` passed: tier1 failed 0, vet tier0 and guard tier0 failed 0.
That gate lints no comments, so I did not run `lym loom lint-comments`.

Nothing left unfixed.
