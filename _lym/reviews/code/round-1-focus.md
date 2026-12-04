---
round: 1
focus:
  - "Aim of the added decision: with tier2.farm true, does a whole Finalize tier2 run now pick the farm unless the farm is down or busier than this machine? Trace ChooseMachine and the callers that build Placement (records, Now, Host, GateKey, queue reports) for any other cause that can be shown from code or from run records written before 2026-12-04 09:02 +0100, including ways a stale or unrepresentative figure can still keep runs off the farm within the 24 h bound or through the fallbacks."
  - "Reach of the age bound in internal/gateslot/chooser.go: runHistory also feeds the wait simulation and any later re-weighing of a waiting run. Settle what each consumer gets when records age out, such as a holder or ticket whose key or tier has no recent run, a host with none while the other has some, and both with none, and whether each result is correct."
  - "Placement.Now and RunRecord.Start: does every production path that reaches newRunHistory set both in comparable terms (a zero Now or Start, farm-host records, long runs that started before the bound)?"
  - "The new TestChooseMachine row RunsStartedOverADayAgoCountAsNone: does it fail at the review base for the cause it names, and do the existing rows whose records gained a Start still check what their names say?"
  - "Claims in _lym/landing/summary.md and the commit message: check each against the diff and the run records it cites, including the farm and local figures (about 100 s, 350 s, 458 s, 7 s), whether the statement about weighings before 08:52 agrees with the statement that no record holds a weighing of a whole Finalize tier2 run, whether the figures show the changed path was reached, and what an idle hub's weighing picks."
  - "Merge danger: check the two-way door and the blast radius word against what a changed machine choice and a changed run history can affect."
  - "Docs and comments: does every place that describes how a run time is derived from the run log (package doc, ChooseMachine and newRunHistory comments, any repository doc or spec) agree with the new bound?"
---

Seed for round 1.
The diff is one commit that bounds the run history by start age in the machine chooser, with a table row and package-doc lines.
