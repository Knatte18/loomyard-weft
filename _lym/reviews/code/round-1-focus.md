---
round: 1
focus:
  - "internal/dobbyengine/triage.go: does the held-set logic match D6 and F21 — full-since, full-left as the last recorded full tick, the first-run stamp, and the gap rule on every recording tick at every level with the named gap bound (twice the longer of idleCeiling and the probe interval)?"
  - "internal/dobbyengine/triage.go and intake.go: does a note enter the seen set, or get recorded as listed due, only after the post succeeds, and does a failed [dobby intake] notice leave the record uncleared for retry on the next tick?"
  - "internal/dobbyengine/intake.go and internal/beamcli/dobbyintake.go: does the timer run only in the prime's dobby on the owner machine under full, keep the last-listing time and failed issue numbers in state across re-exec, and start the agent over trusted issues alone from a fresh trust read per listing?"
  - "internal/dobbyengine/intake.go: does conclusion run at every autonomy level on done, ended strand or passed deadline, and does a report without done produce the line naming the start time and the intake start verb?"
  - "internal/dobbyengine/config.go and template.yaml: are beam.intake_interval_min (default 60, below 5 refused) and beam.triage_wait_h (default 24, at least 1) validated at load the way beam.halt_chase_min is?"
  - "internal/boardengine/beammodes.go and internal/hubgeom: does the README hub settings row show both keys as the prime resolves them and whether automatic intake runs, under full and under true?"
  - "internal/intakeagent and internal/boardcli/intakestart.go: are the changes licensed by D1, D3 and D4, or do they widen scope beyond the record?"
  - "Tests in intake_test.go and beammodes_test.go: do they cover the acceptance rows with independent expected values, and does the diff add per-case or prose-asserting tests that test economy rules out?"
  - "Decision record entries F22 and D9 name fabric and battencli catch-up changes; the diff touches battencli/dobbywire.go only. Check whether any change the record asks of this part is missing from the diff."
---

Seed focus from the decision record and the diff stat of the review range. Entries name where to look and which question to settle.
