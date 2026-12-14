---
round: 1
ledger:
    - key: record-names-and-round-filenames-retyped
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: run-action-state-refusals-only-resume
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: resumed-halt-reads-open
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: runs-links-dead-without-runs-layout
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: run-action-refusal-order-absent-worktree
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: empty-rows-read-as-absent-worktree
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: halt-end-time-uses-next-call-end
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: viewcli-package-doc-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: symlinked-records-served
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-misstates-goldmark-prior-status
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised ten findings, all open: one BLOCKING, three MEDIUM and six LOW.

- **Records reader** (`internal/viewcli/records.go`): record names and the round filename shape are retyped instead of taken from their owners, and symlinked records are served.
- **Run actions** (`internal/hubview`): only resume is disabled by run state, a run without a local worktree is refused for the wrong cause, and empty rows are read as an absent worktree.
- **Halt history** (`runhalts.go`): a resumed halt reads as open, and its end time is the next call's end.
- **Links and text:** the Runs links answer 404 on a hub with no such layout, the viewcli package doc is stale, and the change description misstates goldmark's prior status.

One question was left untraced by the reviewer and has no ledger key: how the five-second refresh treats a run-rows form holding a picked value.
