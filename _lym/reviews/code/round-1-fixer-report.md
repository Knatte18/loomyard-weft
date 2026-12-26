---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made as proposed in code and test, with other wording than proposed: a cancelled call's earlier records do have rows, and an attempt that falls back to this machine leaves no record, so the text says which attempts are listed."
  - id: F2
    disposition: fixed
---

## Changes

- F1 (fixed differently), commit `586f5754e`: `runReport` adds a `tier_runs` row marked `no_verdict` for a farm attempt with no verdict that sent something.
  No row total changed.
  The report's Long text, the comment of `runReport` and `internal/gatecli/doc.go` say so.
  `TestGateReport` expects the new row.
  Red-checked at tier0 with the new branch disabled: its two cases that list the farm card run failed on the missing `c5` row of `tier_runs`.
  The change description's design decision that said such figures go unreported now says what is reported.
- F2, commit `f6544f42d`: removed the manual-tier line from the Long text of `lym gate test`.
- Self-check follow-up, commit `cbc476f40`: corrected the F1 wording and removed the same manual-tier rule from `internal/gatecli/doc.go`.

Each commit passed `lym gate test --guards ./internal/gatecli ./cmd/lym`.

## Self-check

- fix-code-correctness, MEDIUM ("a cancelled call's runs are not listed" is untrue for records written before the cancel): fixed as proposed.
- fix-code-consistency, LOW (`internal/gatecli/doc.go` still states the manual-tier rule F2 removed from the help): fixed with my own change.
- fix-proposal, LOW (the text promises a row to an attempt that falls back to this machine and leaves no record): fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
