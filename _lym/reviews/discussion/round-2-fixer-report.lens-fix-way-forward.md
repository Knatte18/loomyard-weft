```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked every refusal, next step, row and test the fix added, and whether each can be reached and leads to progress.

Ways forward checked:
- D15: importing into a task is refused and names a new note. This is reachable, because an import without `into`, or an upsert of a new note recording a listed issue, is still allowed.
- D15: importing an issue outside the listing is refused and names the listing. This is reachable, because the intake record keeps the listing.
- D13: re-listing a mailed note whose `issues` grew. This is reachable, and a failed send retries on the next tick.
- D13: seeding the seen set. This is reachable on the first pass with no seen set. A pass whose login does not read leaves the set unseeded, and the next pass seeds it.
- D14: promoting only when `issues` match the latest triage line. This conflicts with D14's bundle step (finding 1).
- D9: the action for a relayed escalation. This is reachable with a circling verb, `lym loom resume` or a `goto`.
- D9: a covered severe stall chased once its cover ends. This is reachable on the kind's own interval.
- D7: the chase on the opening tick, and the one-line row. These are reachable because the loop runs `severeHalts` before `gateHolds`.
- D5 AC rows: the relayed escalation, the hand-back after the unreadable-build fallback, and a halt at a wait-reminder row. Each can be built from states the code produces (`drive.go` 540-549).

Findings:

1. MEDIUM. Changed text: D14's new bullet "It promotes a note only when its `issues` are the ones the latest `[dobby triage]` line for it names; a note whose `issues` have grown since waits for the line that lists it again."
   Summary: D14's bundle step itself grows the kept note's `issues`, so the new rule refuses the promotion that the next bullet makes straight after the merge.
   Evidence: `lym board merge` carries the removed entries' issues onto the kept entry (`internal/boardengine/store.go:1195-1205` `carriedIssues`, applied at `store.go:1360`). D14's bundle bullet says "folds the others into it with `lym board merge`, and promotes the kept note". After that merge, the kept note's `issues` no longer match its own latest triage line, so the orch must wait for D13's re-list on a later tick. Only then can it promote. The order the bundle bullet states cannot be carried out, and every bundle costs an extra triage round.
   A wording that removes the conflict: the rule compares against the issues the latest lines name for the kept note together with the notes merged into it.

Calls made:
- grep for `Issues` in `internal/boardengine/merge*.go`: my context did not show where board merge handles `issues`. The file does not exist.
- grep for `MergeTasks` and `Issues` in `internal/boardengine`: to find the merge function and any issue handling.
- grep for `func (s *Store) Merge` and `Issues` in `store.go`: confirmed that `carriedIssues` carries removed entries' issues onto the kept entry.
