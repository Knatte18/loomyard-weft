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
    reason: "The proposed sentence made the arbiter hand on at asking the operator and at `lym loom decision replace`, where contracts/stencils/loom/loom-template-arbiter.md gives it a way of its own (name the narrower run; record the edit as a decision). The sentence written lets the arbiter's prompt decide, and hands on only where the prompt gives no way."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1, F6 (`efeb42d81`): four rows in `jobPhraseRows`, in `contracts/stencils/jobtexts_test.go`.
  Two are owned by the run-calls spec, for the parent's and the arbiter's sections.
  The other two are owned by `orch-role-review-request` and `orch-role-findings`.
  Red-checked: with all four phrases pasted into `contracts/orchrole/role-beams.md`,
  `TestJobTexts_JobPhraseOnlyInItsOwner` failed with one error per row; the paste was removed and the tree was clean.
- F2 (`7dd2be009`): `autonomy-kind-run-post.md` again tells its reader never to ask the operator for a whole tmux-tier run.
  `_lym/landing/summary.md` names the run post's own next step under `## Design decisions`,
  and its phrase-table line now names the new owners.
- F3 (`582e63c54`): `loom-template-arbiter.md` says which parts of the escalation brief bind the arbiter.
- F4, fixed differently (`ab0b3bcb1`, `918d22e43`): one sentence in the arbiter's section of `loom-run-calls-spec.md`.
  The first commit holds the proposed sentence, and the second replaces it after the self-check.
- F5 (`c21f3eea3`): `role-review-request.md` states what a request line names.
- F7 (`352faf2f1`): the comment in `bouncer-fragment-decision.md` says "cause line".

The last gate run, over `./contracts/specs` and `./contracts/stencils` with `--guards`, passed.
The comment lint and `lym loom validate-description` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (the F4 sentence reads as a hand-on for every tmux-tier case): fixed with `918d22e43`.
- fix-proposal, MEDIUM (the F4 sentence conflicts with the arbiter template): fixed differently with `918d22e43`.
  The fork's example wording addresses the arbiter as "you", while the spec speaks of it in the third person.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
