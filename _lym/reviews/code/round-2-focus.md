---
round: 2
focus:
  - "internal/sheddriver/drive.go, handBackRefusedAttempt: when ReadStatus errors or finds no status after a refused arbiter attempt, which stop key, identity and class does the hand-back carry, are the facts, the settle stamp and the row recorded, is the arbiter attempt closed so a restarted driver does not resume it, and does a test in internal/sheddriver reach that branch?"
  - "internal/sheddriver, the order of closeStop and the step in run (drive.go): for each outcome of a step handed an arbiter attempt (taken, refused, busy, step error, undecodable envelope), which stop identity and class does a following hand-back carry, and do the comments in drive.go and doc.go and the tests say the same?"
  - "internal/sheddriver/stopidentity.go, openFoundStop, loadStops and settledStopAt: with the stop record unreadable, alone or together with the settle records, do the doc comments, the Deps.StopRecord doc in drive.go, the log messages and the tests in stopidentity_test.go match which identity is opened and when?"
---

The entries cover the failure paths around the refused-attempt hand-back and the unreadable stores.
