```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals (F1, F2, F3) as carried out, looking for cases where a proposal is wrong or breaks something.

- **LOW**, changed text: F2's "once for each lag line" wording in `internal/dobbyengine/doc.go` (tenter policy watch bullet) and the `tenterpolicy.go` header, and "once for each distinct lag line" / "once per lag line" in `_lym/landing/summary.md`.
  - **Problem:** the proposed wording promises more than the code does. `TenterPolicyState.Lag` holds only the last posted line, so a line that returns after a different one is posted again.
  - **Case:** the lag reads `lags x` (posted), then `lags x and y` (posted), then `lags x` again, when the orch brings `y` in line. The third read has `lag != seen.Lag`, so `lags x` is posted a second time, although it is not a new distinct line.
  - **Evidence:** `watchTenterPolicy` compares `lag != seen.Lag` and records `TenterPolicyState{Fingerprint, Lag: lag}`. Its own doc comment states this correctly ("once it differs from the lag line State.TenterPolicy records"). "Once each time the lag line changes" would match the code.

F1 as proposed: I built no breaking case. The implementation also returns `lagErr` on the unchanged-state early return, which the proposal's literal "return at the end" would have missed.

F3: no findings.

I made no further tool calls and created no throwaway repositories.
