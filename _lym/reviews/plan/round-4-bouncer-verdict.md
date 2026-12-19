---
verdict: CIRCLING
rationale: "F10 (BLOCKING), on key hand-written-tenter-refusal-in-test open since round 2, is still open and unchanged: card 3 lines 56-62 were not edited although the decision record's entry fixes the edit."
---

# Round 4 judge verdict

F10 is the only finding of round 4.
It is BLOCKING, so it counts as a gating finding on its key, which the facts list as open in rounds 2 and 3.
The review reports card 3 unchanged and its changes file empty, so the loop made no progress on it.
No finding is relabelled, and the review carries no `## Focus departures` section.

The fix needs no new ruling.
F10's `fix` key states the whole edit to card 3's two missing-layer rows, following the decision record's entry "Card 3's missing-layer rows inject an opaque error, not tenter's text".

## For the parent: card 4, reported outside the findings

The review also says `_lym/plan/04-tent-settings.md` (the `gate` column, lines 78-79, and the `SwitchOnRunsUnderTheHubsOnePolicy` bullet, line 92) writes `internal/gateslot`'s config by hand or names no writer.
It says this breaks `PATTERN-test-stand-ins` and the record's entry "Card 4's tests write the gate config through configengine.Set", and would be BLOCKING.
The round check admits no new finding on an unchanged hunk, so the review left it out of `findings`, and no fixer is required to apply it.

This is a conflict between two rules of the round.
The constraint clause makes a violation of a listed entry gating and lets the entry win over the rest of the prompt.
The incremental rule kept this one from becoming a finding.
It is not in the ledger and is not what this verdict rests on, but it stays unapplied unless the parent has card 4 edited along with card 3.
The edit the review gives is to call `configengine.Set` with `gateslot.ConfigSpec()` and `gateslot.ScoperKey` in the `gate` row, and to name the same call with value `go` in the `TestCodeRunConfinement` bullet.
