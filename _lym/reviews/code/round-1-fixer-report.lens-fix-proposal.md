```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (fix-proposal lens).

**Finding 1 (BLOCKING): F1's board-parent scope re-mails already reported events once a run's board parent changes.**

- **Changed text:** `internal/dobbyengine/reportflush.go#unreportedEvents` (`parents[task.Slug] = task.BoardParent`) and `internal/battencli/dobbyreads.go#DobbyTasks` (`BoardParent` from `boardengine.ParentBeam`).
- **Concrete case:**
  1. A member of `beam-x` lands at `full`. Its event is batched with `beam: beam-x`, and the `beam-x` dobby flushes it and stores the id in its own mark.
  2. `beam-x` later lands and its project entry reads done, while the member entry is still on the board.
  3. `ParentBeam` skips done projects (`!isDone(project)`, `internal/boardengine/parentbeam.go`), so the member's `BoardParent` becomes the next open beam or the prime.
  4. The prime's `ReportMark` never held that id, and the flush reads every event since `mark.Since`, which is the prime's mark creation.
  5. The prime therefore mails every already reported batched event of every `beam-x` member again, as far back as the record's retention and its own mark's start reach.
- **Other trigger:** moving an entry to another project re-lists its history to the new parent's dobby in the same way.
- **Before the fix:** `parents` was empty for non-released tasks in production, so scope followed the event's fixed `beam` field and nothing was re-listed.
- **Contract it breaks:** the decision record says an event "is reported once". The `reportFlush` doc says it lists the events "not yet reported".
- **Gap in the review:** its "Unverified" note on done beams says only which dobby the run scopes to, not that already reported events are mailed again. No test covers a scope change between two dobbies.
- **Possible directions:** the decision record requires the board lookup, so a fix has to keep it and still not re-list. One option is to scope by `Beam` whenever the board parent differs only because the beam is done. Another is for `BoardParent` to count done beams.
- **Related, not verified:** if a project becomes a beam, or an entry moves under a beam with no live dobby, while its runs are driven elsewhere, their batched events now scope to a worktree that never flushes them.

I found no concrete breakage in the F2–F8 proposals as applied. F9 edits only the change description.

Tool calls:
1. `Bash` (`sed` of `internal/dobbyengine/gatehold.go` lines 180–300, plus a `grep` in `internal/proc`): to see what text F2's new gate-hold event stores. My context held only lines 1–140 of the file. It raised no finding.

I created no throwaway repositories.
