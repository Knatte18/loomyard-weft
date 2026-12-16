---
round: 1
focus:
  - "Trace the strand name end to end: how reed forms a piecer's name (slug, role, numbered forms) in the prime's dobby and in a beam's dobby, against `callerOf` and `hubgeom.DobbyStatePath` in `internal/tendercli/cli.go`. Does the check read the record of the dobby that started the piecer in every case, and can any non-piecer name be read as a piecer or the reverse?"
  - "`PiecerRun` matches by strand name alone. Can reed hand a name to a later piecer, or keep an entry after its strand has ended (settlement, stop dropped, restart or re-exec, failed state write, records written before the `strand` key existed), so that a piecer reaches a run it was not started for, or none at all?"
  - "`startPiecer` writes the state record only after `StartNamed` returns with the agent running. Can the piecer call a tender verb before its entry is readable, or can another writer of the state file lose the entry or the `Strand` field?"
  - "Follow each of pause, hold, resume and revive from a piecer through every check on its path, not only `refuseCaller`: does anything further down (tender, reed, creel, sandbox guards) still refuse it or give it wider reach than the one run? What does `revive` of that run act on?"
  - "Which verbs and ways forward does the piecer's settlement table and prompt name (`hold`, `respawn` and the rest)? Do they match what the new refusals and reach allow, including the command forms a piecer is told to type and the run slug when the stall is a beam or the prime?"
  - "The caller rules are stated in `internal/tendercli/doc.go`, command help, stencils and other docs. Does any statement of who may pause, resume or revive still disagree with the new piecer reach?"
  - "Do the new tests in `internal/tendercli/cli_test.go` and `internal/dobbyengine/piecer_test.go` exercise the real path: a numbered piecer strand in the accepting case, a beam dobby's record, and a failed record read?"
---

Seed focus for round 1, drawn from the decision record's three build bullets and the committed diff.
The entries are questions to settle; none states a finding.
