---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed early return was not made. It skips the next key even when that key measured a rate below the bound: a kind-and-model with no rise, under a kind rated 0.1 points an hour, would return the bound of up to 1.5 instead. Instead a quiet key's one point over its active time caps whatever the next key or the account gives (forecast.go, rateOf)."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1: `rateOf` in `internal/shuttleengine/claudeengine/forecast.go` caps the fallback rate at one point over the active time of each key that reached the minimum with no rise.
  The reviewer's worked values hold: 1.5 for the disjoint case, and the existing zero-rise rows keep 1 and 3.
  The rule is stated in the `rateOf` doc comment, `doc.go`, `docs/reference/claude-accounts.md`, the `TestMeasureRates` comment and the change description.
  Added the `TestMeasureRates` row `AQuietKeyTakesNoMoreThanOnePointOverItsOwnTimeFromABusyAccount`.
  Red-checked: with the cap removed from the account fallback it ran and failed, `6, true; want 1.5, true`; restored, with a clean `git diff`.
- F3: the change description's door is `one-way`.
- F4: a machine file holding `claude.pacing.target` is warned of once per file, with the unset and set commands, and without the account-key sentence.
  The unverified fact holds: `configengine.Unset` removes any dotted key, a retired one included, and the mapping it leaves empty.
  `machineAccountKeys` and `readMachineAccountKeys` are renamed to `machineRetiredKeys` and `readMachineRetiredKeys`.
  The `LoadConfig` doc comment and `docs/reference/claude-accounts.md` say the warning is given.
  No test was added for the warning.
- F5: the change description's Tests section names both moved totals.

A comment check after the round found wrapped or over-long lines in the `rateOf`, `retiredKeyWarningsOf` and `AccountOverview` doc comments.
They are rewritten as one sentence per line, with no change to code.

Commits: `37ff193d1` (F1, F4), `4bb142b04` (F4, from the self-check), `208164d21` (the comment lines).
The package gate passed before each commit.
`lym loom validate-description` passed after the last edit of the change description.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the change description's "Only the whole account's rate keeps the one-point bound" read as false beside the new per-key cap; fixed, it now says only that rate is still raised to one point.
- fix-proposal: no findings.
- fix-affected-set, LOW: the retired pacing target's warning reached only the log, not the account overview; fixed, the overview carries it, and `docs/overview.md`, `docs/reference/claude-accounts.md`, the `AccountOverview` doc comment and the change description say so.

## Disputed

## Deferred

## Rulings
