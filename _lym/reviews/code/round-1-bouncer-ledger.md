---
round: 1
ledger:
    - key: build-rows-without-format-step
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: format-failure-leaves-dirty-tree
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: skip-notes-not-in-row-output
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: testdata-go-fixtures-rewritten
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: finalize-ignores-format-carry
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: gofmt-removal-trailer-unmeasured
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: overview-fmt-refusal-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: loomshed-doc-omits-withformatstep
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: ruff-windows-venv-path
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1, the first round, opened ten findings.

The gating ones are these:

- build-rows-without-format-step (F1, BLOCKING): the arras Weave and sampler Sampler-Session rows never run the format step on a review that approves at once. The fix moves where the step runs, so the new text needs a fresh review.
- format-failure-leaves-dirty-tree (F2): `Step.Run` must restore the original bytes when the commit fails.
- skip-notes-not-in-row-output (F3): the fix changes the `FormatStep` and `WithFormatStep` signatures to carry notes to the row's output.
- testdata-go-fixtures-rewritten (F4): the go-format kind must skip testdata paths.

Two decisions are for the parent:

- finalize-ignores-format-carry (F5): either accept that Finalize runs every tier again, or keep `RanOnTree` on carried passes.
- gofmt-removal-trailer-unmeasured (F6): the removed gofmt test's Loosened-Check trailer gives a reasoned cause, not a measured one.

The low-severity findings are wording and documentation fixes plus one portability fix: the overview.md wording (F7), the loomshed doc (F8), the ruff path in a Windows venv (F9) and the blast radius line (F10).
