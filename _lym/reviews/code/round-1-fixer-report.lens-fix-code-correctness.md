```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed (fix-code-correctness lens).

**[MEDIUM] A decision the arbiter's resume applied is reported as withdrawn**

- **Changed text:** `internal/loomcli/circling.go`, `circlingVerb`, the override branch `case !stands:`. It refuses with "...and the arbiter's conclusion withdrew it", and its way forward says to record the decision again.
- **Summary:** "not pending" is read as "withdrawn". But a decision the arbiter's resume applied also reads as not pending, so in that case the verb wrongly says it was withdrawn and tells the parent to record it again.
- **Concrete input:**
  1. The parent records `accept` over a live hold.
  2. Before the mark lands, the arbiter writes a `resume` verdict. Its precondition passes because the parent's decision is pending (`resumePrecondition` in `internal/shedarbiter/call.go`).
  3. The call saves an envelope with an empty cause.
  4. The driver relaunches and the Bouncer settles the decision.
  5. `endArbiterAttemptAt` returns `concludedFirst=true`.
  6. `decisionPending` returns false, because `shedadapters.PendingCirclingDecision` returns `exists && !settled` (`internal/shedadapters/circling.go:252`).
  7. The verb exits 1 with "the arbiter's conclusion withdrew it". Re-running the verb is then refused, because the run is no longer awaiting at that escalation.
- **Who can withdraw:** only `withdrawClosedDecision` withdraws, and it runs only on a hand-on or on a non-resume verdict.
- **Suggested direction:** `endArbiterAttemptAt` already reads the envelope, so it could also return the envelope's `Verdict`. The verb could then name a resume conclusion as having applied the decision, instead of reading "not pending" as withdrawn.
- **Same issue on the failed-end path:** when `endErr != nil`, the same `!stands` reading applies.

**Other checks:**
- Every other changed branch traced correctly with a concrete input: concluded first with the decision standing, a failed end with it standing, a failed decision read, the strand re-read, and the new overridden branch in `settleExisting`.
- `endArbiterAttempt`'s only callers are `preRun` and the test fake, and both match the new signature.
- The fixer's run showed each added or changed test row failing under its break.

**Tool calls:**
- Read `WriteArbiterEnvelope` and `ReadArbiterEnvelope` in `internal/loomengine/arbiter.go`. My context had their names but not their bodies, and I needed to know whether an envelope read can see a partial write.

No throwaway repositories created.
