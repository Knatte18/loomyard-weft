---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Not as proposed in two places: the traces are said to hold tenter start checks with LYM_TENTED=1, since the matches are the step process's own check lines and not an agent's record; and the gate tier result is said to close only the first trial's missing tier run under the policy, not its whole red step 3, which also held a tented agent's own refused gate call."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report, round 1

## Changes

- `docs/research/area-trial-sandboxes-round-3.md`: F1, F2, F3, F5, F6, F7, F8, F9 and F11.
  Line 99's unverified 19:10:39 time is dropped (F2).
  The step 7 row also takes a `green` verdict (F5).
- `docs/research/README.md`: F10, with the proposed wording rearranged to fit the line limit.
- `_lym/landing/summary.md`: the corrections F1, F2, F3, F5, F8 and F9 name; `lym loom validate-description` passes.
- Board: new notes `drift-config-stale-reinterpret` and `trial-writer-task-profile` (F9);
  corrected `tenting-git-policy-missing`, `tented-stuck-writer-no-revive`, `area-trial-sand-a8d11e-decisions`,
  `tenting-dotnet-nuget-denied` and `drift-defer-parent-only`.
- `lym gate test --guards` passed before the commits. No test was added or changed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM (summary states the NuGet cause as fact): fixed.
- fix-code-consistency, LOW (NuGet note states the cause as settled and omits the gate failure): fixed.
- fix-code-consistency, LOW (drift defer note title omits the operator's shell): fixed.
- fix-code-consistency, LOW (no revive account for `sb-closed-reach` in the report): fixed.
- fix-proposal, MEDIUM (trace evidence overstated): fixed.
- fix-proposal, LOW (first trial's step 3 overstated as closed): fixed.
- fix-proposal, LOW (summary NuGet cause; same as the consistency MEDIUM): fixed.

## Disputed

## Deferred

## Rulings
