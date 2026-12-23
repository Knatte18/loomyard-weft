```yaml
lens: fix-consistency
outcome: reported
```

Task: check that this round's change set agrees with its surroundings (fix-consistency).

1. **LOW: D3, "Both edges serve that check alone and never hold a start."**
   - Summary: this contradicts the sentence two lines above it, and the start condition.
   - Evidence: the added text says of a front task "since an open one holds the action's start". The D3 start list requires that "no front task is open in the prime", and D7's rationale says "An open front task holds every action's start (D3)". The old sentence covered only the held-task edge, where it was true. For the front-task edge a reader can take it as lifting the start condition.

2. **LOW: D5, the new 30-minute limit, against its twin in the support log's question ledger.**
   - Summary: the ledger still gives the answer without the limit.
   - Evidence: `support-log.md`, Question ledger: "When is a deploy done? Resolved: once the dobby runs the installed binary (D5). Auto-pick: a task that needs the new version must not start from the old one." D5 now settles a success after 30 minutes without a re-exec, so such a task can start from the old dobby. D5's own rationale was changed to "within that limit", but the ledger was not.

3. **LOW: D3, "A write that adds to an action's `depends_on` an entry under an open beam is refused", against D6 and D9.**
   - Summary: D3 does not say whether the board's own rewrites are exempt, while D6 and D9 both exempt them.
   - Evidence: D6 lists slugs the board "strips or rewrites by itself, at a prune, a removal, a merge or a rename of another entry", and D9 now lets those through on a running and on a done action. Merging a waited-on entry into a beam member would put a member slug into the action's `depends_on`. D3 reads as refusing that write, and D9 reads as letting it through. D3's Bound covers only an entry moved under a beam.

The other changed places agree with their siblings:
- D4 and D5 on the stop mark
- D4 step 5 with D3
- D6 with D9 on done actions
- D10 with D5
- the criteria for D2, D3, D4, D5, D6 and D9
- the Review lines
- the Notes
- the PATTERN texts

Further tool calls: none. No throwaway repository was created.
