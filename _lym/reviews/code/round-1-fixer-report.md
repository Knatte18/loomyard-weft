---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `internal/creelcli/doc.go` now says the daemon places a tented sender, an untented strand sender and a program or EXTERNAL sender in no strand pane by the strand identity records, the last two while the hub's tenting is on or cannot be read.
  It agrees with `placementChecked` in `internal/creelengine/server.go`.
  Fixed as proposed, in commit 51a89dcef.
- Checks: `lym gate test --guards ./internal/creelcli` passed in tier0 and tier1, and `lym loom lint-comments` reported no finding.
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
