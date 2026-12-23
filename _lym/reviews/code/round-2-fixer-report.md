---
dispositions:
  - id: F1
    disposition: fixed
---

## What changed

- F1: `contracts/specs/gate-timed-host-spec.md` now says a comparison with a side the farm cannot run is reported to the parent,
  and that no call of it runs again on another host.
  The line allowing `--host local` when no farm serves the package or local times are recorded is unchanged,
  as is the description of when the farm cannot run a side.
  Committed as 936c89938, after `lym gate test --guards` passed (tier0 computed scope and guards, tier1 guards).
  No test added or changed: the change is static prose, so there was nothing to red-check.

## Self-check

No fork reported a finding.
`fix-code-correctness`, `fix-code-consistency` and `fix-proposal` each returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
