---
verdict: CONTINUE
rationale: "F3, relabelled from LOW to MEDIUM, is design-class on the key pick-during-program-lifts-slot-limit, open since round 1: its own entry shows the recorded ruling is built by no commit, so a picked count still lifts gaming mode's slot limit."
---

**The relabel (F3, severity LOW to MEDIUM, class stays `design`).**
The review entry shows the mislabel.
The severity matches what the key carried while it was an open choice.
The entry now reports that the choice has been ruled, that no commit of the range builds the ruling, and that the code does the opposite:
with `--slots 1`, a pool of 4 and a listed program running, a picked count gives the farm all 4 slots, also when the pick lowers the thread count.
A test row and the user-facing texts assert that behaviour too.
A ruling in the answer key that is wholly unbuilt, with effect on the machine while the program runs, is MEDIUM.
This is the only departed finding.

The key was open in round 1, so the decision rule gives `CONTINUE`.
The other eleven round-1 keys are resolved, and the round carries no BLOCKING finding.
The review has no `## Focus departures` section.
The review's `APPROVED` verdict was not used as a signal.
