---
round: 1
ledger:
  - key: resume-adopts-edited-done-card
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-loses-earlier-fixer-commits
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: package-doc-promises-last-rung-fixer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reentry-docs-omit-dependency-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-webster
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings, none BLOCKING.

- The resume of an in-flight batch compares card ids only, so an edit to a done card is adopted by the post-batch restamp. The proposed fix is one call to the existing check.
- A batch built after a verify stop moves `LastEnd`, so the run summary loses the earlier fixers' `fix:` commits and `Pattern-Departure:` trailers. The proposed fix adds a field to the recorded state, so it needs a fresh review. The review left open how a test would show it.
- The three LOW findings are about text: the package doc's last-rung sentence, the docs of the re-entry and resume, and the blast radius line in the landing summary.
