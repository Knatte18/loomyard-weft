---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1: `_lym/landing/summary.md` refusal bullet now names each counted session by kind and hub, a reservation also by worktree, with the `forecast_test.go` example form.
  The third `## Design decisions` bullet now states the shipped choice.
  The description validator passes.
- F2: `**Door:**` is now `one-way`; `**Blast radius:**` stays `accounts`.
  The self-check found the first `## Design decisions` bullet ("No reinterpretation ships") now contradicted the door, so it now says the cap holds only at or above `claude.pacing.fallback_from`.
- F4: added `fabriclayout.HubOfClaudeAccountsDir` beside `ClaudeAccountsDir` in `internal/fabriclayout/hubpaths.go`.
  `hubNameOfAccountDir` in `forecast.go` now calls it and no longer restates the layout.
  Committed as a025ece94 after `lym gate test --guards` passed over `internal/fabriclayout` and `internal/shuttleengine/claudeengine`.
  `lym loom lint-comments` passed.
  No test added: `forecast_test.go` already builds its input through `ClaudeAccountsDir`.
- F1 and F2 changed only `_lym/landing/summary.md`, which the loop commits, so they have no commit of mine.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM: first `## Design decisions` bullet contradicted the `one-way` door; fixed as proposed in the bullet above.
- fix-proposal, LOW: same stale bullet; fixed together with the consistency finding.
- fix-proposal, LOW: "by kind and hub" for launches unconfirmed; disputed, premise false: `forecast.go:208` builds each launch's place from `hubName(entry.Hub)`, and `forecast_test.go:220` asserts `build in models`. No change.

## Disputed

None as a finding of the review.

## Deferred

None.
The `decision`-class finding F3 went to the parent and is not part of this report.

## Handed to the parent

None.

## Rulings

None.
