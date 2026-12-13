---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Carried out as proposed, then the self-check reworded the template.yaml sentence and added the depends_on exception to README.md and docs/overview.md (commit c6c43debc), since F2 made the proposed wording incomplete."
  - id: F4
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

Commit `0a1e5e1e5` (F1, F2, F3, F4, one group since their files chain):

- F1: `contracts/orchrole/role-triage.md` proposes tasks, a lone note included.
  The ask below `full` in `internal/dobbyengine/triage.go`, `README.md` and the `[dobby triage]` paragraph of `docs/overview.md` say the same.
  The overview line was not named by the review.
  The `feature` note rule in the role file now says "goes into no group", and the skip rule "out of every group", since "bundle" no longer covers a lone note.
- F2: `contracts/stencils/beam/beam-template-triage-agent.md` leaves a note with `depends_on` out of every group and reports it `waits`;
  a `depends_on` refusal is no longer named beside the parked one.
- F3: `docs/overview.md`, `README.md` and `internal/dobbyengine/template.yaml` name the level.
- F4: the merge-only steps in the stencil and the role file are worded for a bundle.

Self-check commits `64f8c6c83`, `6e3d96eab` and `c6c43debc`: see below.

No test was added or changed, so nothing was red-checked.
`lym gate test ./internal/dobbyengine ./internal/orchengine ./contracts` passed (tier0, 1751 of 1751) on the final tree.
`lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- S1, fix-code-consistency, LOW (`role-triage.md`, "Each group becomes one task" names no level): fixed, commit `64f8c6c83`.
- S2, fix-code-consistency, LOW (`autonomy-kind-triage.md`, "naming the notes bundled"): fixed, commit `6e3d96eab`.
- fix-proposal, MEDIUM (the orch is never told of a note with `depends_on`): disputed, premise false.
  `settleTriageAgent` sends the settle text, which lists the waiting notes, to the batched report or as a `[dobby triage-agent]` line
  (`internal/dobbyengine/triageagent.go:388-409`, `:415-440`).
- S3, fix-proposal, LOW (README and template.yaml carry no `depends_on` exception): fixed, commit `c6c43debc`.

## Disputed

No review finding is disputed.
The one disputed fork finding is under Self-check.

## Deferred

Nothing.

## Rulings

None.
