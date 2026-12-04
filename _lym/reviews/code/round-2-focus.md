---
round: 2
focus:
  - "internal/gateslot/chooser.go, `runHistory.expected` and `hostFigure`: when one host has fewer than 3 runs of the tier and gate key started within the last day but has shorter runs of the tier under other keys, which figure does each host get, in both directions (this machine short of runs, the farm short of runs)? Does a whole Finalize tier2 run then go to the machine the decision record expects, and is the farm figure sent as the lease's ExpectedSeconds (`startWait` in internal/gatecli/farmchoice.go) and read by other weighers' `farmWait` a sound estimate?"
  - "Do the `ChooseMachine` doc, internal/gateslot/doc.go and the rows of `TestChooseMachine` in internal/gateslot/chooser_test.go agree with the fallback order the code takes, and does each row still pin the behaviour its name states?"
  - "internal/gateslot/chooser.go, `Placement.localWait`: what run time does a local holder or waiter get when its tier had no run on either host within the last day, which retained runs feed that figure, and do the function docs and the package doc state how the age bound applies to it?"
  - "internal/gateslot/doc.go and the `historyMaxAge` comment: do their statements about how long a figure from before a host setup change can affect the machine choice match the code on every path, the holder and waiter run times included?"
  - "_lym/landing/summary.md, Cause section, and the commit messages of the review range: check each claim about the 2026-12-04 weighings and the farm's finalize tier2 figure against the run records, including whether septim ran whole finalize tier2 runs at 08:43, 08:48 and 08:49, whether any record before 10:00 holds a weighing, and how long the slow figure from the 2026-12-02 18:20-18:33 runs (458 s, 456 s, 1241 s) could have held."
---

The entries cover the areas the fixes after round 1 are expected to touch.
