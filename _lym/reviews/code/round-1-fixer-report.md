---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## What changed

- F2 (`da9997de2`): `docs/overview.md` names the `driver` profile and what it is for.
- F3 (`01b4679ea`): the exploration rule in `internal/heddleengine/board-policy.md` covers trials and `driver` tasks.
- F4 (`c8c1983f8`): the two comments in `internal/fabriccli/roleguard.go` name `driver` runs.
  The same commit corrects the research-only wording about bench-pair removal in `internal/battenshed/doc.go`.
- F5: `_lym/landing/summary.md` says `**Blast radius:** hub`; `lym loom validate-description` passes.
- Self-check follow-up (`61dafb494`): `contracts/stencils/raddle/raddle-template-agent.md` gives a part that only runs things the `driver` profile.

F4 and F5 hold only while the bench-pair widening stays.
A ruling that reverts it must also undo the `roleguard.go` comments of `c8c1983f8` and set the blast radius back to `profiles`.
The `internal/battenshed/doc.go` wording is correct either way.

No test was added or changed, so none was red-checked.
`lym gate test` passed on `internal/heddleengine`, `internal/fabriccli`, `internal/battenshed` and `contracts/stencils`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW, F4 and F5 depend on the widening being kept: fixed, by the note above.
- fix-affected-set, LOW, the raddle template never names `driver`: fixed.

## Disputed

## Deferred

## Rulings
