---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made the proposed narrowing, except the refusal reads \"a run agent's call of this form is refused\" instead of \"of it\", since \"it\" read as the whole tier and so contradicted the one-test way forward (self-check S1)."
  - id: F2
    disposition: fixed-differently
    reason: "Appended the proposed route, but without \"rules which package's or test's run counts as the proof\": the scope is closed at Code-Review, so no record can carry that ruling. The finding is MEDIUM, its fix text defers it, and the parent asks the operator or files a board note and accepts (self-check S3)."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed bullet let an arbiter replace a board entry's own whole-run requirement with a narrower proof and said nothing about ruling a finding in scope. The bullet now forbids both acts and hands on when the board entry or record asks for the run (self-check S2, S4)."
  - id: F5
    disposition: fixed
---

# Fixer report, Code-Review round 1

## Changes

- F1: `tmuxTierRefusal` and its doc comment, the `wantRefusal` literal and test comment, the `gatecli` package doc, the orch role, the `lym loom decision add` help and the Code-Review rubric now claim only that a run agent's `--tier` or `--upto` call naming no package is refused, and the refusal sends a whole run to the parent.
- F2: the rubric bullet raises a `decision` finding when the answer key itself asks for the whole run.
- F3: the orch role names the narrower run under `autonomy: full`.
  The `decision add` help carries the same clause.
- F4: the arbiter stencil states the limit.
- F5: `_lym/landing/summary.md` calls the blast radius `stencils`.
  Its body follows the other changes, and `lym loom validate-description` passes.
- Red check: `TestTmuxTierRefusal` through `lym gate test --tier 0 ./internal/gatecli`, run twice.
  With the way forward cut to "ask for it", and later with "of this form" removed from the refusal, the rows expecting the refusal failed on the string mismatch.
  Both breaks were restored and `git diff` was empty afterwards.
- Gate: `lym gate test --gate code-burler-fix` passed on the final text, and `lym loom lint-comments` against the merge base reported ok.

## Self-check

- S1, fix-code-correctness, LOW: "a run agent's call of it" read as every call of the tier. Fixed with own wording, "of this form".
- S2, fix-consistency, MEDIUM: the arbiter bullet and the add help forbade recording but not ruling a finding in scope. Fixed as proposed.
- S3, fix-proposal, MEDIUM: the rubric sentence named a ruling the closed scope cannot record, and gave no severity or defer text. Fixed.
- S4, fix-proposal, MEDIUM: the arbiter bullet let an arbiter narrow a requirement the board entry itself holds. Fixed as proposed, by handing on.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
