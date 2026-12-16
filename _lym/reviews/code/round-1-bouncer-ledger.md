---
round: 1
ledger:
  - key: autonomy-triage-stencil-misses-waits-rules
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: readme-describes-old-triage-at-full
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: tenter-sections-dropped-from-package-doc
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: release-write-project-exception-keeps-drafts
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: hand-on-asks-release-of-released-tasks
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: settle-line-says-none-on-unread-board
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: retrocli-doc-names-two-writes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: glossary-triage-agent-omits-release
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: release-write-depends-on-reach-wider-than-described
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised nine findings: four MEDIUM, four LOW and one NIT, none BLOCKING. No design-class finding is above LOW, so the loop converged.

- Most findings are text left behind by the change: the autonomy stencil, the README, the retrocli package doc, the glossary and the moved tenter doc sections.
- Two concern what the orch is told after a triage: the hand-on ask and the settle line.
- Two concern the release write. The project exception waits on the parent's ruling. The wider `depends_on` reach can be fixed in either the guard or its description.
