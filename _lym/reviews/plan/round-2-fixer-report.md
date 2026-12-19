---
dispositions:
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Plan review round 2 — fixer report

## Changes

- F19, card 13: added `closesWindowAt` under Create, `battenCLI.windowClosed` under Edit and `pastOpenWindow` under Uses;
  added the Intent bullet and the `closesWindowAt` and `pastOpenWindow` rows of `TestArmRules`; the ImpactSummary counts the added member.
- F19, card 14: the reopen test's deletion bullet names the `closesWindowAt` and `pastOpenWindow` rows,
  and the `HubSlots` case reads one hub as another beam's dobby and as the prime's own.
  The case keeps a run that holds no slot, so it still shows `HubSlots` acting on a rule that leaves a run out.
  A window case at Land with `batten.close_window` on shows `windowClosed` acting on `closesWindowAt`.
- F20, card 17 step 3: every harness, fake and recorder type a surviving test declares moves into `rig_test.go` or the flow rig.
  The clause that claimed D2's criterion followed from the moved cases' fakes is gone.
- From the self-check, card 14: the continue-pass case runs under a verdict that answers a covering pause,
  and the seeded-run case runs no reconcile and no window command.

`lym loom validate-plan` reports `ok` with informational findings only.
No test was run or red-checked, since the round changes plan cards only.

## Self-check

- fix-consistency: no findings.
- fix-claims, LOW, the Land window case did not require an Open-Window history entry: fixed.
- fix-proposal, MEDIUM, card 17 said no test file of the package carries a build tag: fixed, the sentence names `rig_test.go`.
- fix-affected-set, MEDIUM, nothing held that a continue pass runs under a covering pause: fixed.
- fix-affected-set, LOW, the reopen test's fresh-start row had no counterpart: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
