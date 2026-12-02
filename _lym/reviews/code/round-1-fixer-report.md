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
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

Each finding is one commit, since no two share a changed file.

- F1 (`91169b3ae`): `isRunStatus` in `internal/boardengine/board.html` accepts `parts.length >= 2`, so a `running · Weave · Weaver` status counts as run-held and gets no Release action.
- F2 (`6f63ba8b3`): `internal/driftengine/doc.go` names `--to Weave` as the default fix route.
- F3 (`a07eed9c2`): the display-only implementer field is described in `internal/boardengine/doc.go`, `internal/loomcli/doc.go` and `docs/overview.md`.
- F4 (`f12236adc`): the replace refusal in `internal/loomcli/decision.go` says "implementer session" and "reaches the implementer inline".
- F5 (`3ca9b09da`): `docs/loomyard-overview.svg` labels the pipeline box `Weave`.
- F6 (`4cc8d3aab`): the subtest in `internal/loomcli/status_test.go` is named `HandbackForWeave`.
- Self-check LOW (`54b6ec36a`): the `RunStatusShowing` line added for F3 is broken at the colon so it stays under 120 characters.

No test was added or had an assertion changed, so no red-check applies.
The gate for `./internal/loomcli`, `./internal/boardengine` and `./internal/driftengine` passed (3480 passed, 0 failed) before the last doc-comment edit.
A `board.html` test was not found, so F1 has no test.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: LOW, the `RunStatusShowing` doc line ran past 120 characters. Fixed.
- fix-proposal: reported, no findings.
- fix-affected-set: reported, no findings.
  It noted other descriptions of the two-field form (`loomcli/wiring.go:341`, `contracts/orchrole/role-beams.md:125`, `plugins/ly/skills/board/SKILL.md:212`) that stay true as producer-form descriptions, and raised none.

## Disputed

None.

## Deferred

None.

## Rulings

None.
