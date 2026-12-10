---
round: 3
entries:
  - key: d6-template-build-outside-bounds
    status: closed
    finding: F3
    reason: "The fix lives in _lym/discussion/decision-record.md (outside git, behind the _lym link, so no commit names it). D6 lines 180-186 now say a test's --- PASS line holds its pre-Parallel setup, every template build it is the first to copy, the shared bare build and lock waits, citing go1.26.8 func (t *T) Parallel and hubforge templateFor; template.go:156-177 confirms the first caller builds under slot.mu. Only the other tests' pre-Parallel setups fall outside both bounds, and D1's measured figure holds the 12 s. D1 lines 51-54 state that the alone figure holds the build and that a split over copies of one registration keeps it, so a split flow still above 6 s splits into flows over registrations of their own. That differs from the proposed shrink remedy but cuts the build, and it agrees with D4's rule that a registration holds every run its steps land. D7 line 199 counts the added start states."
---
