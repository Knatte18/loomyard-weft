```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (the ruled first-read sentence in `watchTenterPolicy`'s doc comment and in the tenter policy watch section of `doc.go`).

**[LOW] The added sentence suggests a refusal will always come, which contradicts the sentence two lines below it in `doc.go`.**
- Changed text, `internal/dobbyengine/tenterpolicy.go` (`watchTenterPolicy` doc) and `internal/dobbyengine/doc.go` (tenter policy watch section): `A change made before a machine's first read shows only at the next launch's or restart's refusal.`
- Case: before the first read, the policy changes to content this machine has already approved, for example a revert to earlier content. The first read records the new digest and posts nothing. The next launch is not refused either, so nothing ever shows the change. Read plainly, the sentence says a refusal will come.
- Evidence: the bullet just below it in `doc.go` reads `Without it the next launch or restart stops, unless this machine already approved that content.` Prior F4 was resolved on the condition that no site claims "a refusal is certain". The new sentence brings that claim back, at least by implication.
- Possible wording that stays within the arbiter's ruling: `A change made before a machine's first read shows at most at the next launch's or restart's refusal.`, or add `if any`.

I created no throwaway repositories and made no further tool calls.
