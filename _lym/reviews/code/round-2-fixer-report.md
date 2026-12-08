---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- **F1** (fixed as proposed): in `_lym/landing/summary.md` under `## Design decisions`, the third bullet now says three things.
  The prompt passage that tells a writer to commit its report as a file reaches only a run that sets `darn.report_dir`, and the docs profile sets none (`internal/runprofile/template.yaml:96-98`).
  This change only reports such a run's empty landing and keeps its description findable.
  Landing a bench or study run's report as a file is left to a follow-up.
  `internal/runprofile/template.yaml` is unchanged, as the ruling asks.
  `lym loom validate-description` returns `ok: true`.
  No commit was made, because the change description lives under `_lym` and this round never commits there.
  No test was added or changed, so nothing needed a red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
The arbiter ruling on F3 was already folded into F1's `fix` key, and F1 carries it out.
