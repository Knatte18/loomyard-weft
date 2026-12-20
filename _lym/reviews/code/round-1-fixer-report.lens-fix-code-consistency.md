```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the fix-code-consistency check of the round 1 fix change set.

**Finding sets I left unchecked:** none. I searched the sets for F6 (statements about budget alerts), F3 and F4 (label wording and consumers) and F1 (label expectations in tests).

**Findings**

1. **LOW: F6 reworded `docs/overview.md:1177`, but its twin still says every budget event is sent.**
   - `pattern/PATTERN-tent-exits.md:49` reads: "The prime's dobby sends each tenter budget event to the orch and, with its slack button on, to Slack, and cuts the host a line names to 253 bytes."
   - The dobby now passes over events whose label names another hub.
   - This is the statement F6 corrected, in a `PATTERN` file.

2. **LOW: a code comment in F6's set says the same.**
   - `internal/dobbyengine/loop.go:305` reads: "TenterBudget reads tenter's events file and alerts the orch and Slack on each budget event."
   - "Each budget event" is false for events of another hub's starts.

3. **LOW: F3 added a long-hub exception that one sibling comment does not have.**
   - `internal/tenting/paneline.go:35` still says, without exception: "A PaneStrand start's label takes the strand name the line's shell holds in place of its run."
   - `labelWords` and the `PaneStrand` field doc now say that a hub name over half the byte limit gets `Label` as it stands.

The rest agrees:
- The F1 label expectations in tests are all literals now.
- `foreign` is the only comparison of a label's hub with a hub name.
- The F7 trailer is right that `dobbyengine` uses only `ParseStartLabel` and `LabelText`.

**Tool calls**
- Searched the repository's docs and code for budget-event and budget-alert wording: my context held only `docs/overview.md` and `tenterbudget.go`.
- Searched `internal`, `docs` and `cmd` for `--label`, `PaneStrand` and `<hub>/`: my context did not hold the sibling comments and docs.
- Searched the tests for hub-name derivations, and the code for `LabelText` and `foreign`: my context did not hold the other test files or callers.
