---
round: 1
focus:
  - "internal/shuttleengine/run.go, Runner.start: the carry-over append and the notice both test the ResumeSessionID of different spec values (the caller's spec before, the reassigned spec after resumeInterrupted or the fresh fallback). Settle whether the prompt block, the notice and the run record's CarriedInstructions agree in every path: caller-set resume, shuttle's own interrupted resume, a resume that fails and falls back to freshSpec, and a plain fresh start."
  - "internal/shuttleengine/run.go and crashresume.go: a caller-set ResumeSessionID whose run never comes up, or is retried. Settle whether the carried instructions stay in the new run's record so a later fresh start still carries them, as the commit message and doc.go claim."
  - "internal/shuttleengine/carryover_test.go, TestStart_CarriesOverOperatorInstructions: the new row and the carriedIntoPrompt logic. Settle whether the test asserts the prompt, notice and record from independent literals, whether resumingInstructionEngine and resumeFakeEngine exercise the caller-set resume path, and whether the row duplicates an existing resume test in the package."
  - "Callers that set ResumeSessionID on their own spec (internal/orchcli/start.go, internal/landingshed/prsession.go, internal/loomshed/samplersession.go): settle whether any of them relied on the carry-over block in the resumed prompt, or reads Run.CarriedInstructions on the assumption that the prompt carried them."
  - "Doc comments in doc.go, run.go and rundir.go that the diff changes: settle whether each claim about when the block is appended and what the record keeps matches the code, and whether any other doc or spec in the repository still states the old rule."
  - "Commit message trailer: settle whether Root-Cause names the defect the diff's fix removes."
---

The change is small and sits in one package; the focus is on path agreement between prompt, notice and record, and on the test's independence.
