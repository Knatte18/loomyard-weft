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
    disposition: disputed
    ground: every fix worse
    rebuttal: The proposed row cannot fail. With the unreadable-review guard replaced by ignoring the error, an unreadable review of the round before yields an empty previous set, which matches no carried finding, so the round settles as Stuck exactly as the guard returns "". The row would pin nothing and break the red-check rule.
    evidence:
      - internal/shedadapters/bouncerstalemate.go:31
      - internal/shedadapters/escalationfacts.go:149
  - id: F7
    disposition: fixed
---

# Fixer-report, Code-Review round 1

## Changes

- F1: `contracts/orchrole/orch-role.md` gains a rule for creel mail from a fixer that hands back a plan-recasting ruling: record an `--amends-plan` decision, then goto Plan-Write and resume, never Plan-Burler-Review. It sits after the settled-plan Plan-Write sentence. The unverified premise, that `goto --to Plan-Write` is accepted while the plan is under review, was not checked in code.
- F2: the `Cause stalemate` bullet gains the Code-Review `--in-scope` route, and the brief detail of `redeferredCarriedDetail` now ends "where the task's scope is closed, rule in scope a finding the record already asks for."
- F3: `docs/overview.md`, `internal/shedrecipe/recipe.go`, and, found by the self-check, `internal/loomengine/template.yaml` and `internal/loomengine/config.go` say 0 turns off the unchanged-rounds check only.
- F4: `_lym/landing/summary.md` blast radius is `loom`; `lym loom validate-description` passed. The file lies under `_lym` and is not committed.
- F5: row `BlockingCarriedFindingDeferredInBothRoundsEscalates` added to `TestBouncer_CarriedFindingDeferredAgain`. `carriedReviewContent` now writes verdict BLOCKING for a BLOCKING finding, since an APPROVED review holding a BLOCKING finding does not parse. Red-checked: dropping the BLOCKING half of the gating condition made the row fail with `Call() outcome = "stuck"; want "awaiting"`; restored and green.
- F7: `internal/shedadapters/doc.go` reworded as proposed.
  The gate then flagged the first line as a wrapped sentence, so the text is now three whole sentences, one per line, with the same meaning.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM: twins of the F3 wording in `internal/loomengine/template.yaml` and `config.go` — fixed.
- fix-consistency, LOW: F1 paragraph placement left "then" without its antecedent — fixed, the paragraph moved after the Plan-Write sentence.
- fix-consistency, LOW: `carriedReviewContent` doc line over 120 characters — fixed.
- fix-proposal, LOW: F1 paragraph placement — merged with the finding above, fixed.
- fix-proposal, LOW: the brief's in-scope sentence was unconditional — fixed, it now names findings the record already asks for.
- fix-affected-set: no findings; it noted the two F3 twins, already fixed.

## Disputed

F6, every fix worse: see the frontmatter. The row's outcome is the same with and without the guard.

## Deferred

Nothing.

## Rulings

None.
