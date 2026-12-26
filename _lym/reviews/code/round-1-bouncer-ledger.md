---
round: 1
ledger:
  - key: farm-fallback-overclaimed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: finalize-gate-local-sentence-too-absolute
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: nearer-directory-build-props-hides-threshold
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-way-to-find-first-threshold
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: warning-severity-fails-warnaserror-build
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: research-outcomes-name-no-slug
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round. The review found nothing BLOCKING and said the change does what the board entry asks.
The open items are sentences in `docs/dotnet-hub.md` that claim more than the code or MSBuild does (where gates run, where the CA1502 threshold file goes, how to pick the first threshold, `warning` severity), plus the missing slug in two research outcomes and their index lines.
