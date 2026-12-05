---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (`5b8d3a61b`): `internal/creelengine/slackpost.go` now declares `OperatorMarker`, `KnockOffPhrase`, `HeldPhrase`, `ReleasedPhrase`, `MergeReadyPhrase` and `SplitReadyPhrase`.
  `slackKindPhrases` is built from them with `strings.Fields`.
  `internal/slackengine/knockoffmention.go` sets its same-named constants to the creelengine ones; no import cycle, the gate builds.
- **F2** (`5b8d3a61b`, `02171a243`): `knockOffHeader` falls back to `legacyKnockOffPrefix` when `KnockOffPrefix` does not match.
  creelengine keeps the earlier phrase as the exported `LegacyKnockOffPhrase`, from which both the slug reader's entry and `legacyKnockOffPrefix` are built, so the two cannot drift.
  New row `AnEarlierSevereHaltPostMentionsTheOperator` in `TestOutboundRead_KnockOffPostMentionsTheOperator`.
  Red-checked: with the legacy `CutPrefix` replaced by `found = false`, the row failed at `knockoffmention_test.go:153` (the posted text lacked the `<@U1> ` mention); restored.
- **F3**: `_lym/landing/summary.md` blast radius is `autonomy`; `lym loom validate-description` reports ok.
  The file sits under `_lym`, so it is not committed.
- **F4** (`1703abf94`, `3794f9620`): `adoptLegacyKnockOffs` assigns the memory under `severe` whenever it is non-empty, and its doc comment says so.
  The `severe` subtest in `TestState_RoundTripKeepsUnknownKeys` now also writes a `knock_off` memory with a post of key `Old/1` and still asserts only `Build/1` remains.
  Red-checked: with the `knockOffEmpty(run.KnockOff)` condition restored, the subtest failed at `state_test.go:62`; restored.
  The second commit only re-wraps a comment for the comment lint.

Gate: `lym gate test` over `creelengine`, `slackengine`, `dobbyengine`, `reportengine` and `slackcli` passed (tier0, 2499 passed, 0 failed); after the last change `creelengine` and `slackengine` passed again.
`lym loom lint-comments` is ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW: a stale `knock_off` memory is revived when an earlier build cleared its own `severe` after this build wrote `knock_off`.
  Disposition: not changed.
  No signal in the record separates this from a legitimately kept `knock_off`, so any rule that drops it also drops live memories; the review's `fix` names the same residual gap, and a repeat costs at most one post or chase.
- fix-affected-set, LOW: the earlier knock-off words were a literal in two packages.
  Disposition: fixed; one `LegacyKnockOffPhrase` constant now feeds both (`02171a243`).

## Disputed

None.

## Deferred

None.

## Rulings

None.
