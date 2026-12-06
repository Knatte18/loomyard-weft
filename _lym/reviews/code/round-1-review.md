---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: contracts/stencils/darn/darn-fragment-make-change.md:33
    summary: The inserted paragraph separates "Before any of them" from its antecedent "The measurement calls", so the ask-first rule now reads as if it covered the note-filing steps rather than the measurement calls; the same defect sits at contracts/stencils/darn/darn-fragment-make-change-gated.md:60.
    fix: "In both contracts/stencils/darn/darn-fragment-make-change.md:33 and contracts/stencils/darn/darn-fragment-make-change-gated.md:60, replace `Before any of them, ask your parent` with `Before any measurement call, ask your parent`, keeping the rest of each line unchanged and the two fragments word for word alike."
    origin: lens:code-correctness
  - id: F2
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:32
    summary: The blast radius `stencils` names less than the diff can break, since internal/heddleengine/board-policy.md is a heddle-shipped policy that board-keeping sessions read, not a stencil.
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** stencils` to `**Blast radius:** prompts`, one word covering both the darn stencils and the shipped board policy."
    origin: handler
---

### [LOW] Ask-first rule lost its antecedent

**Location:** `contracts/stencils/darn/darn-fragment-make-change.md:33`, and `contracts/stencils/darn/darn-fragment-make-change-gated.md:60`

**Issue:** Before the change, "Before any of them, ask your parent…" directly followed "The measurement calls of an entry whose deliverable is itself gate measurements … fall outside these rules."
The new paragraph now sits between them and ends on "name that note in the change description's design decisions", so "them" reads most naturally as the steps just listed.
A writer may then file the note before posting, or treat the parent-approval rule as covering only those steps.
The rule itself is not contradicted, since the new text says "say so in your post to your parent", but the reference is now loose.

### [LOW] Blast radius names only the stencils

**Location:** `_lym/landing/summary.md:32`

**Issue:** The diff changes two darn stencils and `internal/heddleengine/board-policy.md`, the shipped board policy embedded by `shipped.go` and read by board-keeping sessions.
`stencils` does not cover that policy, so the line names less than a wrong change could break.
The `two-way` door is correct: the diff changes no record or board format, no config meaning, deletes nothing and pushes nothing outward.

## Rejected

- Unrequested scope in generalizing from "the gate's own cost" to "a `lym` verb its own change alters": the entry's reason holds for any `lym` verb, and the darn fragments keep the rule inside the gate-measurement clause (lens code-scope dismissed it too).
- Missing tests: the diff is static stencil and policy prose, exempt under the rubric's test-economy rule, and adds no prose assertions.
- Names of the tooling in the summary and stencils: the repository is lym itself, so `lym`, board notes and the change description are its own subject.
- The two fragment copies differ: the added paragraph is word for word the same in both, in the same rule list right after the gate-measurement exemption.
