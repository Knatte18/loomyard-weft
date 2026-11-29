---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: contracts/stencils/burler/burler-step-fix.md:58
    summary: The new sentence orders every fix key that proposes validator-refused text to be fixed differently, which overrides the Dispute step the disposition order decides first and leaves no deferral exit.
    fix: "In contracts/stencils/burler/burler-step-fix.md, replace line 58 with: \"A `fix` key that proposes text the validator refuses, such as prose on the `**Door:**` or `**Blast radius:**` line, is never fixed as proposed: give it its disposition in the order above, and when you fix it, mark it fixed differently and write a form the validator accepts.\" Keep line 57 as it is. In _lym/landing/summary.md, change the second sentence of the `burler-step-fix.md` bullet under `## Changes` to: \"A `fix` key that proposes refused text is never fixed as proposed; a fix of it takes a form the validator accepts.\" Then run `lym loom validate-description`."
---

### [MEDIUM] The validator-refused-fix sentence overrides the disposition order

**Location:** `contracts/stencils/burler/burler-step-fix.md:58`

**Issue:** The fix step decides each finding's disposition in a fixed order, Dispute first, then Fix with your own change, then Fix as proposed (`burler-step-fix.md:33-47`).
Line 58 says, with no condition, that a `fix` key proposing text the validator refuses "is fixed differently".
Take a blast-radius finding whose premise is false, because the line already covers what the diff can break, and whose `fix` proposes a list of packages.
The order sends it to Dispute (`premise false`), but line 58 tells the fixer to edit the line anyway.
The sentence also leaves out the deferral that line 45 gives an own change that would leave the write surface.
Its wording otherwise agrees with the report: "fixed differently" is disposition 2's term and the report's `fixed-differently` value (line 88).
The answer key asks only that the fixer validate, not that this subset skip the dispute rule, so the sentence contradicts a rule the answer key left in place.

## Rejected

- code-correctness F2, that the rule gives no exit when `lym loom validate-description` itself errors: the fix step's existing rule already defers what the fixer cannot do alone this round, with the reason in the fixer-report (`burler-step-fix.md:49-51`), and a broken `landing.yaml` is such a case.
- code-correctness F3, that "never prose or a list" forbids a list-item line: the phrase says what the line holds, its value, and a list marker before the label does not make the value a list. Nothing in it refuses a form the validator accepts (`internal/summaryparser/description.go:202`).
- code-affected-set note on the rubric banner's "carries no top-level stencil markers": it was already false at the review base, so the diff does not introduce it, and the lens raised it as no finding.

## Focus answers

- `burler-step-fix.md`, the `Change description rule`: the second sentence closes off dispute and deferral for a finding whose `fix` proposes refused text (F1). Its term agrees with the `fixed-differently` disposition value.
- Every fixer that may edit `_lym/landing/summary.md` can act on the rule.
  Only source-scope fixers reach the file (`internal/burlerengine/prompt.go:357-381`).
  `_lym` is a symlink into the weft worktree, so an edit there runs no git against a `_lym` path.
  `lym loom validate-description` is a lightweight verb, and it reads the anchor's `_lym/landing/summary.md` under every loom recipe (`internal/loomcli/wiring.go`, `cli.go:362`).
  No shell guard or heddle row denies it.
- The rubric's two added sentences agree with the spec and the validator.
  The path `{{.specs_dir}}/loom/loom-final-summary-spec.md` matches the deployed layout (`contracts/specs/specs_test.go:64`) and darn's existing use.
  `specs_dir` was already a required marker in this rubric.
  "`one-way` or `two-way` alone" and "one word alone" admit nothing the validator refuses, and refuse nothing it accepts.
- `_lym/landing/summary.md`: the diff bears out its claims.
  Every Code-Burler-Fix row (darn, jacquard, sampler) composes the shared fix step.
  Plan, discussion and raddle fixers run overlay scope, whose write surface excludes the description.
  The `two-way` door and the `stencils` radius fit a prose-only stencil change.
  F1's fix updates the one sentence the change alters.
- `lym gate test ./contracts/stencils` passed at tier0.
