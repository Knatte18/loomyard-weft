---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The ruled sentence was added at both sites as proposed, then given the tail `, if one comes`. As proposed it reads as a certain refusal, which the sibling line `Without it the next launch or restart stops, unless this machine already approved that content.` (internal/dobbyengine/doc.go) and resolved prior F4 rule out: a change to content this machine already approved is never refused."
---

## Changes

- **F1** (fixed differently), in commits `5602e9bac` and `be7f5aac9`.
  `watchTenterPolicy`'s doc comment in `internal/dobbyengine/tenterpolicy.go` and the tenter policy watch section of `internal/dobbyengine/doc.go` each gain, right after their first-read sentence:
  `A change made before a machine's first read shows only at the next launch's or restart's refusal, if one comes.`
  The review's proposed wording lacked `, if one comes`, so it implied a refusal always follows.
  The self-check's fix-proposal lens raised this, and it is fixed in the second commit.
  No code or test changed, so there was nothing to red-check.
  `lym loom lint-comments` answers ok, `go vet ./internal/dobbyengine` is clean, and the tier0 gate on `./internal/dobbyengine` passed 1247 of 1247.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no sets left unchecked.
- fix-proposal, LOW: the added sentence implies a certain refusal, which contradicts the sibling line in doc.go and resolved F4. Fixed differently: I added `, if one comes` at both sites instead of the lens's `at most` wording, so the ruled sentence stays as written with only a tail added.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
The arbiter's ruling `arbiter-r1-69c39d`, which F1 carries, was already settled before this round and was carried out through F1's fix key.
