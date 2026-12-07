---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed sentence says there is one set-hook, but internal/reedengine/ownwindow.go:332 also sets a window-resized hook; the report and the change description name both."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Besides the six proposed names, psmux src/control.rs at 05764f18 formats %message and does not format %begin, %end or %error in format_notification; the bullet's list now matches the function."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed claim that a control client in shared mode is still its own session's is not settled by src/server/shared/mod.rs or src/control.rs; the bullet says that was not examined."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1: `nameRepairRead` replays the five calls of `repairNames` in order, and the report's table row reads 5 per read.
  The four runs were repeated with `lym gate test --tier 2 --host local`, each passing; both polling runs started 252 processes.
  The report's figures and `_lym/landing/summary.md` carry the new measurement.
- F2: the report and the change description name both `set-hook` hooks.
- F3: the capture and wait-mark derivations are rewritten; the totals are unchanged.
- F4, F5: the psmux bullets are corrected against the source at `05764f18`.
- F6: the first fix commit carries the `Pattern-Departure: PATTERN-test-speed` trailer.
  `package_budget_sec` defaults to 60 in `internal/gateslot/template.yaml`, and a search of the hub's config found no override.
- F7: the study moved to `docs/research/reed/tmux-control-mode-probe/`, and the index links follow.

No test was added and no assertion changed, so nothing was red-checked.
`lym loom validate-description` and `lym loom lint-comments` passed.

## Self-check

No fork returned a finding: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set.
fix-proposal and fix-affected-set left the psmux claims of F4 and F5 unchecked.
The fixer then read them from psmux's source, which led to the second commit.

## Disputed

## Deferred

## Rulings
