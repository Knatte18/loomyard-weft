---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- **F1** (fixed as proposed), commit `fc3e6aecf`:
  - `internal/gatecli/doc.go`, Confinement section: two lines stating that `grants.yaml` must allow no network access, `network.access: none`, so a gate's test run has no network, and that lym does not check the policy.
    The proposed text was split at its semicolon to keep each line under 120 characters.
  - `internal/shuttleengine/template.yaml`, the `tenting` comment: the clause after "with the policy in _tenter-gate in the hub's Bolt checkout".
  - `docs/overview.md`, the gate bullet: the clause after "from `_tenter-gate/` in the Bolt checkout", on its own continuation line.
  - `lym gate test ./internal/gatecli ./internal/shuttleengine` passed: 2635 passed, 0 failed, 44 skipped.
    `lym loom lint-comments` reported ok.
    No test added or changed, so nothing to red-check.
- Self-check follow-ups:
  - `internal/shuttleengine/template.yaml`: the parenthetical now gives the key form `network.access: none` in place of "network access none", matching the other texts (commit `ecc0fd15a`).
    `lym gate test ./internal/shuttleengine` passed: 1639 passed, 0 failed.
  - `_lym/landing/summary.md`, Gate shells bullet: added the line stating that `grants.yaml` must allow no network access, `network.access: none`, and that lym does not check the policy.
    `lym loom validate-description` reported ok.
    Not committed, since `_lym` belongs to the loop.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the change description left out the no-network rule — fixed (summary.md line added).
- fix-proposal, LOW: the template comment wrote "network access none" rather than the key form — fixed differently from the review's proposed text, which used the spaced form; the fork showed the template already holds colon-space text in comments and no test substitutes `access`, and the gate passed with the key form.

## Disputed

None.

## Deferred

None.

## Rulings

None.
