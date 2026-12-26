```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals for F1, F2 and F3, which the fixer carried out as proposed.

no findings

- **F1:** the new wording matches the code, since a sent move clears `run.dismissed` and only a confirmation is held for the gap. The earlier grep showed no other copy of the old "spaces startup-gate dismissals" text, and the gates passed.
- **F2:** a partial send (`sent > 0` with an error) needs a sequence of at least two keys, and both engines return exactly one. Dropping the row and `failKey` removes no reachable behaviour. `perGap` is still used by another row.
- **F3:** this is a rename plus a failure message, with no change to what the test asserts.

No further tool calls, and no throwaway repository created.
