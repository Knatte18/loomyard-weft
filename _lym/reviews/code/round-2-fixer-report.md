---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added the Design decisions bullet, but not with the proposed wording. The proposal promises the notice to every such run, while a runner without a notifier only logs (internal/shuttleengine/loginrestart.go:105, internal/shuttlecli/cli.go:144) and a restart on an unexpired token sends none. Its sentence that no Claude Code command runs from inside the tent is narrowed to the renewal."
---

## Changes

- F1, fixed differently: `_lym/landing/summary.md`, `## Design decisions`, has a new bullet `Runs waited on from inside a tent are not renewed.` after `After the fact only.`.
  It says such a session is restarted only on an unexpired token another process stored.
  Without one, a run with a notifier sends the `[tenter]` notice and a run without one only logs.
  The renewal runs no Claude Code command from inside the tent.
- `lym loom validate-description` reports `ok` after the last edit.
- No code or test changed, so no gate ran, no test was red-checked and there is no repository commit.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, MEDIUM, the notice is promised to runs whose runner has no notifier: fixed-differently.
  The bullet also names the run that only logs, and orders the notice after the restart condition.
- fix-code-consistency, MEDIUM, the same notifier gap: fixed-differently, merged with the finding above.
- fix-code-consistency, LOW, the notice is stated as unconditional although an immediate restart sends none: fixed.
  The notice sentence now opens with `Without such a token`.

## Disputed

## Deferred

## Rulings
