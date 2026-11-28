---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The two deletions were made as proposed. The proposed replacement sentence ends \", and its caller judges the rest\", which hands the uncounted operator cases to any caller of Settle, while internal/stopclass/stopclass.go says the orch classifies the run-question and operator-step stops and the PATTERN entry says no other package decides who settles a stop class. The line reads \"Settle answers the counted cases alone.\" instead."
---

# Fixer report, round 1

## Changes

- F1: added `TestLevelAndVerdict_HoldTheirRecordedStrings` in `internal/stopclass/stopclass_test.go`, comparing each `Level` and `Verdict` constant with a literal.
- F2: added `internal/stopclass/export_test.go` with `TableClasses`, and a two-way class-set check at the end of `TestSettle_TableRows`.
- F3: the `internal/stopclass` entry of `pattern/PATTERN-leaf-packages.md` no longer names readers.
  The proposed sentence is broken at its semicolon into two lines, to stay within the line limit.
- F4 (fixed differently): removed the orch-relay sentence and the list of other settlers from `internal/stopclass/doc.go`.
  The closing sentence of that paragraph reads "Settle answers the counted cases alone.", without the proposed "and its caller judges the rest".

Commits:

- `108de27d5` F1, F2
- `d848efcdb` F3
- `aed5c0a46` F4
- `25214833a` self-check: test file header line break
- `1c20af3aa` self-check: F4 closing sentence

`lym gate test ./internal/stopclass` passed after the last edit (tier0: 32 passed, 0 failed, 0 skipped).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency 1, LOW (the `LevelOff` comment in `internal/stopclass/stopclass.go` still states the orch's relay): disputed, every fix worse; see Disputed.
- fix-consistency 2, LOW (test file header broken at a list comma): fixed as proposed, as two sentences.
- fix-proposal 1, LOW ("its caller judges the rest" assigns the judgment to any caller): fixed as proposed, with the lens's first wording.
- fix-affected-set: no findings.

## Disputed

- fix-consistency 1, ground `every fix worse`.
  The sentence "LevelOff relays to the operator every halt the orch does not settle." is the one statement of what the level `false` means (`internal/stopclass/stopclass.go:54`).
  The comments on `LevelOn` and `LevelUnattended` define their levels the same way, by what the orch does (`internal/stopclass/stopclass.go:56-59`).
  Removing or rewording it to speak of `Settle`'s verdict alone loses the meaning a reader needs to pick the level.
  The rule F4 rests on covers `doc.go` only.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
