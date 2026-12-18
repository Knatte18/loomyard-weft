verdict: fixed

## Parent changes

## Fixes

- d5fb7cd36 fixes TestNotifyHalt_CarriesTheRunsAutonomy: this branch's route sends a run's post to the autonomy module at every level, so the test's off section, which still expected the beam's orch, now asserts the module's mail, its autonomy stamp and its orch fallback at both halts and off; the test passes at tier 2, and the commit carries a Loosened-Check line for the dropped orch-at-off assertion.
