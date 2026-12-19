---
round: 1
focus:
  - "internal/dobbyengine/reexechold.go with internal/selfexec/selfexec.go (Replaced, changedTwice): when a further deploy replaces the binary while a hold stands or after it lifted, or a stat fails, what happens to reexecHeldSince? Does the bound still hold as doc.go and the comments state it, given a deploy follows every landing, and is the logged standing time right?"
  - "Work refused while the hold stood (spawn and heldExits in passes.go, starts.go, parked.go, owed full passes, pending lifts): on the tick the hold lifts, and on the ticks after it, does each run and task get the pass it is owed, including when nothing else wakes the loop?"
  - "The path from the lift to the re-exec (the CheckBinary call in loop.go, holdReexec in internal/beamcli/dobbydeps.go, the failed re-exec case): with passes running again, can the re-exec still happen, and does every statement about when it happens match the code?"
  - "The decision record's Idea asks to measure how long the hold stands and to change it if it costs runs real time: what do the commit message, the comments and the change description claim about that cost and about the five-minute value, and is each claim backed? Do the log lines let that standing time be read from the log?"
  - "The new case in internal/dobbyengine/passes_test.go: does it check what its name says, and which behaviour of the bound (restart of the hold, re-exec after the lift, the log lines) is left unchecked?"
  - "Comments and docs that still describe the hold as lasting until the re-exec, across internal/dobbyengine and the docs, and whether the reflowed landing-line bullet in doc.go keeps its meaning and follows the comment conventions."
---

Seed focus for round 1, set from the diff `57c226c71..HEAD` (two commits, four files in `internal/dobbyengine`).
The decision record holds only a goal section; its other sections are empty, and there is no list of further artifact paths in it.
