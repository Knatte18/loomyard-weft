```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: I checked every sentence the fix added or rewrote that states a fact about the code against HEAD.

**[MEDIUM] D1 Bound says the guard always refuses the later write**
- Changed text: "The board's write lock orders the two writes, and D5 refuses the later one, since its note no longer loads as a note; when the orch wrote first, the agent reports that note `gone`."
- Problem: D5 judges only the triage strand's writes, so it refuses the later write only when the orch wrote first. When the agent writes first, the orch's sweep write comes later and passes no triage guard. That write is never refused.
- Evidence: D5 says "A board opened by a session of the `triage` role reads that record". The guard hooks only that role, as `checkIntakeStrand` returns nil when `b.intakeListing == nil` (`internal/boardengine/intakeguard.go:59-61`). In the agent-first order, the sweep finds a task or no note rather than a note. That is a different settlement from the one the sentence states.

**[LOW] D5 points `Store.carriedIssues` at the wrong file**
- Changed text: "(`Store.carriedIssues`, `internal/boardengine/store.go`)"
- Problem: the method is defined in `merge.go`. `store.go` only calls it.
- Evidence: `func (s *Store) carriedIssues` sits at `internal/boardengine/merge.go:27`. The call is at `store.go:1252`.

These claims hold:
- `replayFields` has no `created` field (`replay.go:193-232`).
- `mergeOrders` is in `merge.go`.
- The task-priority refusal is in `task.go:382-384`.
- `applyDraftRule` skips a note made a task only when its slug is in `released`.
- A raddle promote fills `released` (`board.go:161-168`).
- `deliversBatched` reads `Report.Level(slug)`.
- A run event's beam is `d.geom.WorktreeName` (`events.go:40`), so a slug-less settle falls in the flush scope.
- `advanceTriage` and `postTriage` behave on held, seen and uncovered notes as the D6 escalate text says. `Seen` is pruned only for notes that are gone, or at the first triage.
- `Triage.Level` exists (`triage.go:36-37`).
- The cited message of commit `a90c39829` and `piecerContextCap` are as quoted.

I created no throwaway repository.

Tool calls:
- 1: read `advanceTriage`'s head (`triage.go:150-182`), grepped the definition sites of `carriedIssues` and `oldestCreated`, and grepped `recordRunEvent`'s beam field. My context lacked the seen-set pruning, the definition file of `carriedIssues` and how a run event's beam is set.
