---
round: 1
entries:
  - key: foreign-ref-separator-literal
    status: closed
    finding: F1
    reason: "Commit a3f9a0feb drops the separator literal from the depends-unknown Detail at internal/raddleparser/check.go:512, which now reads as F1 asks; the form in the wrapped error is built from boardengine.ForeignRefSeparator in internal/hubboard/foreignhub.go:32."
---
