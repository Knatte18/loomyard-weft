---
round: 1
focus:
  - "Measurement basis (commit f5b6f279e against the record's 'Measure from the dobby log as it stands'): were the hold-start and hold-end lines in the prime dobby's log since 0809ebc34 used as well as the earlier days' re-exec lines? Recompute from the log and main's landings and settle whether the stated split (short holds ending within about four minutes, long ones from about five, almost none between) holds."
  - "What the figures measure: reexecHoldBound runs from the first tick that reads the binary replaced, while the commit message measures from a landing on main to the re-exec. Does the gap between the two (deploy time, tick spacing) change where the short and long holds fall against a four-minute bound?"
  - "Claims in the retune: check 'leaves every short hold alone and cuts each long one', 'which five minutes barely shortened' and the new reexechold.go comment 'so it cuts only the long ones, the ones a long pass in flight causes' against the measured holds and against holdsPassesForReexec."
  - "Scope: the record asks that the measured figures land as the run's finding, retuned or not. Where do the figures land (commit message, change description, summary), and are they specific enough to support moving from five minutes to four?"
  - "passes_test.go: after the bound change, do the hold subtests' sleeps, elapsed-time messages and expected log lines still exercise both sides of the four-minute bound and the fresh bound after a not-replaced tick as their names say?"
---

Seed for a two-file diff that lowers reexecHoldBound from five minutes to four. The weight of the change is in the measurement that justifies it, which the diff itself does not carry.
