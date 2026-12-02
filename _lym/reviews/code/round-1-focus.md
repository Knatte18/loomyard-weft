---
round: 1
focus:
  - "internal/shuttleengine/wait.go finalize: is `run.shadow.states` read safely, with no data race against the shadow's writer and no nil `run.shadow`, on every path that reaches finalize with OutcomeDied?"
  - "internal/shuttleengine/waitshadow.go apiErrorStallBeforeDeath: does skipping dead and unknown states give the right answer when the stall state is followed by a busy or idle state, and when the states slice is empty or the shadow is unavailable?"
  - "internal/shedengine/transient.go and internal/shedtransient: does the new `agent-api-error` class get the right DriverBounded answer and an entry wherever transient classes are enumerated, such as rule tables, docs or specs, so the step loop re-steps it once as the commit message claims?"
  - "internal/shedtransient/shedtransient.go Class: does the new case ordering change the result for an error that is both an API-error death and a spawn-refusal death, and does a mark already on the error still win?"
  - "internal/shedadapters/multillm.go diedError: is every path that maps a died run onto ErrAgentDied covered (chair, writer, and any other seat or advisor mapping), or does one still wrap a bare ErrAgentDied for an API-error death?"
  - "internal/shedadapters/multillm.go diedError: does the error text keep the original message shape that callers or tests match on, given the added parenthesised double %w wrap?"
  - "Docs and comments the diff touches (doc.go files, the Result field comments): do they match the behavior, and do the docs the repository's constraints document names for this kind of change land in the same diff?"
  - "Tests in multillm_test.go, shedtransient_test.go and waitshadow_test.go: do they assert independent literal values rather than recomputing the code's result, does any duplicate existing coverage, and does the behavior that broke before have a test that would catch its break?"
  - "Commit trailers: does the Root-Cause trailer on 140700150 name a defect the diff actually removes, and does the change description's merge danger section, if present, match the diff?"
---

Seed focus for round 1 only; the answer key is the board entry under `## Goal`, whose two asks are carrying the
`api-error` cause to the final `died` outcome and classing the following seat death as transient.
