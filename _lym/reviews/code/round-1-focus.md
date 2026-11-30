---
round: 1
focus:
  - "internal/dobbyengine/parked.go settleParkedRuns with internal/pairteardown/skip.go: which live processes can the close or a hand `lym reed down` end now that a committed mark admits the down? Trace a resumed run whose child driver holds its lock before the mark clears, including one whose dependency reads pending again in that interval, and a yielding pass that is still exiting."
  - "D6's slot rule across internal/battencli/dobbyreads.go (NoSlot), internal/dobbyengine/starts.go (slotsTaken, runsInFlight) and view.go: does every combination of parked, dependency pending, pass in flight and batten or child driver lock held count as D6 says, for the dobby's own tick and for readers that cannot see its flights?"
  - "ParkState lifecycle (Closed, Resumes, CapNoticed): do close-once and the resume cap stay right when a park, clear and re-park, a hand reopen, a dobby restart or a run leaving d.runs happens between two ticks, or when a state write or notice post fails?"
  - "resumeParkedRuns eligibility: compare its gates with those of startReady and the pass planners (pause, Bolt hold, owned elsewhere, ended or absent board entry, absent pair, usage or network holds, catch-up owed). Which runs get a resume that should not, or none that should, and can it spend the cap on refusals that repeat?"
  - "A resume pass that fails to spawn or exits non-zero, through loop.go passExited and the exit handling: what does the dobby then do with a flight marked full, and can any later path re-drive the run without --resume-parked, report it as a dead driver or drop it from the count?"
  - "Tick placement of settleParkedRuns and resumeParkedRuns (loop.go): do they run on every tick D6 needs and before every start path, can a slow or failing close or state error stall or abort the rest of the tick, and do other per-tick consumers of running runs (watch, gate holds, stall or usage chases) still treat a parked run as running?"
  - "CloseParked wiring over reedcli.DownWorktree (internal/beamcli/dobbydeps.go): does it end the processes, reed session and Konsole window D6 names, and behave when the session or pair is already gone, the dobby itself is the caller, or ReadRun cannot read the mark? Check the pairteardown doc claim that this path makes no network call."
  - "Acceptance criteria D6 tier0 and tier2: map each bullet to a test that would fail without the behaviour, including the dependency added after Ahead-Check, resume reopening the session and both crash cases; check the change description's coverage claims and its two-way door and blast radius against the diff."
---

Seed focus only; no round has been judged.
The answer key is the decision record alone (D6's dobby handling and resume, and D10).
