---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Both findings touch the same two files, so one commit (`51749263c`) holds them.

- F1: in `docs/research/trial-step3-rer-1b9c97-decisions.md`, the two `between the ... readings` load rows now read `not read;` followed by their bracketing readings with values.
  A bullet under `## Not run or not shown` says no reading was taken during those calls and that `sar`'s next sample after 21:10:00 is at 21:20:00.
  I checked the `sar` fact against `sar -q` for 2026-12-18: its `22.10` row is 5.42, 7.58, 11.58, its next row is `22.20`, and the host is on CET (UTC+1).
- F2: in `docs/research/README.md`, `the refusal on` became `the loopback bind refused on`.
  In the report, the table's `refusal text` header became `error text`.

One follow-up commit (`a6b04b869`) came from the self-check below: the `cs` row's result cell now reads `every dotnet test failed to start its test host` instead of `was refused`.

No Go package changed and no test was added or changed, so there is nothing to red-check.
`lym gate test --guards` passed before each commit (tier0 guard 298 of 298, tier1 guard 2 of 2).
No comment was changed, so `lym loom lint-comments` had nothing to lint.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW: the `cs` result cell still said `was refused`, so the ambiguity F2 named was only partly gone. Disposition: fixed as proposed, in commit `a6b04b869`.

All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
