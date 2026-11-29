# sheddriver: close three known gaps in halt counting

The driver's bound check reads the number of halts at a row.
Three paths in `internal/sheddriver` could leave a halt unstamped, uncounted or counted twice.

**Refused arbiter attempt.**
While the status still shows the stop the arbiter judged, the hand-back keeps that stop's identity and class,
records its facts and carries the `class:`, `settle:`, `halts_at_row:` and `halt:` stamps.
With the status unreadable or absent, it is handed back at the judged stop's key.
A different stop shown by the status is classified without facts,
so one that has no class that way, such as an awaiting stop, is not stamped.
The stop report now quotes the refusal's error.

- A step handed an attempt no longer closes the open stop before it runs.
  The stop closes once the envelope is read and does not refuse the attempt.
  If a step handed an attempt fails to run and the status still shows the judged stop,
  the hand-back therefore also keeps that stop's identity.
- `CountAtRow` now counts an `Awaiting` entry when a hand-back of any halt-counting class names it,
  not only a review or budget escalation.

**Unreadable stop facts.**
A stop that has no class without its facts, such as a fresh awaiting stop, now takes the unnamed class.
Its hand-back is stamped and counts as a halt at its row.
A class the stop reads without facts, or an escalation class taken over after a restart, is kept.

**Unreadable stop record.**
A restarted driver now gives the stop it finds the identity from the newest settle record at the same stop key
that names one, so a halt already counted is not counted again under a second identity.

- The match is on the stop key alone: current producer, history length and state.
- When no settle record names the stop, the driver now opens a new identity and records the found stop as opened.
  Before, it opened none there, so such a stop can now add to the row's count.
- When the settle records are unreadable too, the driver opens no identity before its first step.
  The stop takes a new identity if the driver later tracks it or hands it back,
  so counting once is not guaranteed in this case.

## Merge danger

**Door:** two-way
**Blast radius:** sheddriver
