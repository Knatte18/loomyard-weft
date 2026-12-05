# Card gate runs tier0 only and passes over a broken integration test

`card-gate-tier0-only` · Task · bug, webster, gate, loom · running · Code-Burler-Review

Imported from [issue #394](https://github.com/Knatte18/loomyard/issues/394).

The card gate passed a card whose change broke an integration test that the card did not list.
The card renamed a setting's values.
One integration test wrote and expected the old value through table rows, so the card's repository search missed it and the card's target list left it out.
The card gate runs tier0 only, so it passed.
An extra tier1 run over the packages with edited integration tests, started by the implementer on its own, found the failure.
The implementer fixed it in the `(fix)` commit.

Why this is abnormal: the gate reported green on a change that broke a test in a higher tier.
A card gate that cannot see integration-tier breakage depends on the implementer choosing to run tier1 by hand, and a card whose search misses table-driven fixtures gets no second check.

What to do: consider having the card gate (or `lym gate card-verify`) also run the tier1 tests of the packages whose test files the card edits, or warn when the card edits integration tests and only tier0 ran.

A related symptom: the card's target list was long, and reading it compacted the implementer's context several times.
A card with that many targets could be split, or its target list could be given in a form that is cheaper to read.

Provenance: task `autonomy-table`; note `weaver-01-autonomy-level-names-a1.md`.
