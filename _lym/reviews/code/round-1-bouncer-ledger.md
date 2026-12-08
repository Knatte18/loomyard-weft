---
round: 1
ledger:
  - key: report-help-claims-read-only
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: records-archive-tags-swallows-remoteurl-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: records-archive-tags-fetches-held-commits
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pattern-pair-remote-enumerates-readers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reportengine-doc-write-contradiction
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger carries forward.
The review found the diff makes the change the board entry asks for and raised five findings, none gating.
F1 asks the report verbs' help texts and package docs to drop the read-only claim now that `reportengine.Open` fetches from origin.
F2 asks `RecordsArchiveTags` to fall back to local tags only on `gitrepo.ErrRemoteNotConfigured`.
F3 asks it to fetch only commits the store lacks.
F4 asks `PATTERN-pair-remote` to name the reader group rather than two verbs.
F5 asks the `reportengine` doc to state its one write without contradiction.
Each fix text fixes its result, so each is mechanical.
