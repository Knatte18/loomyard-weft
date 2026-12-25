---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds, but the proposed wording split the term list from the colon that introduces it and excepted any Claude tool, while the Edit directive section excepts one engine's own edit tool. The bullet now points at that exception instead of restating it."
---

## Changes

- F1 (fixed differently): in `pattern/PATTERN-stencil-ownership.md`, "Engine blocks", the engine-copy bullet now opens with `Apart from the exception under "Edit directive",`.
  The term list and the Edit directive section are unchanged.
  Commits `fed0b23b2` (the proposed wording) and `8080640e3` (the final wording), each after a passing `lym gate test --guards`.
- No test was added or changed, so nothing was red-checked.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, the exception sat between "in Codex's terms" and the term list's colon: fixed as proposed, by moving it to the start of the bullet.
- fix-proposal, LOW, the exception covered Claude tools only, and any tool: fixed with own change, by pointing at the "Edit directive" sentence instead of restating it.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
