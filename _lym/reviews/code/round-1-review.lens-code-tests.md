```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, the test that would fail if it broke.

**Per behaviour, the test that pins it (or none)**
1. A release of a draft stamps `released` — `TestReleaseStamp` "the release stamps it". Pinned.
2. An edit, a run claim and a return from a run to an empty status keep the stamp — `TestReleaseStamp` rows 3–5. Pinned.
3. Going back to draft keeps the old stamp, and the next release stamps again — `TestReleaseStamp` rows 6–7. Pinned.
4. Done keeps the stamp, and reopening a done task stamps again — `TestReleaseStamp` rows 8–9. Pinned.
5. `stampReleases` stamps a task that was no task or did not exist before the write (the raddle promote, which releases a note made a task in the same write, and a merge or new entry released at once): none.
6. Rename keeps the stamp, because `renameSlug(loaded…)` runs before `stampReleases`: none.
7. A merge that removes and re-adds an entry drops its stamp and falls back to Created (a claim in the change description): none.
8. An upsert payload naming `released` is refused — `TestReleaseStamp`'s last assertion. Pinned.
9. `QueueOrder`: front task first, created-date fallback, ties in store order, entries that are not queued last in store order — `TestQueueOrderAndPositions`. Pinned.
10. `QueuePositions` counted per parent (a beam member is 1) — `TestQueueOrderAndPositions`. Pinned.
11. `DobbyTasks` hands the views over in queue order, a held task ahead of later releases — `TestDobbyTasks_ComeInReleaseQueueOrder`. Pinned.
12. `startReady` start order: its code is unchanged; it inherits #11.
13. `MoveInQueue`:
    - to first: `FirstTakesASecondBeforeTheHead`. Pinned.
    - to last when now is later: `LastTakesTheMoveTimeWhenLater`. Pinned.
    - to last when the previous stamp is later than now (`later()`'s other branch): none.
    - middle second of a gap: `BeforeTakesTheMiddleSecondOfAGap`. Pinned.
    - no free second, later tasks shifted: `AfterWithNoSecondToSpareShiftsTheLaterTasks`. Pinned.
    - anchor by handle at index 0: `AnAnchorByHandle`. Pinned.
    - a move that changes nothing writes nothing: `AMoveToTheSamePlaceWritesNothing`. Pinned.
14. `MoveInQueue` refusals:
    - draft, front task, front anchor, draft anchor, self anchor, absent entry, run-agent session: each has a row in `TestMoveInQueue`. Pinned.
    - "no anchor entry": none.
15. `MoveInQueue` admits an orch session (a strand name with a slug and role orch): none in this diff. `IsRunAgentSession` existed before the diff; whether its own tests cover the orch case is unchecked.
16. `MoveInQueue` and `queueSlots` scoped to one parent (a beam queue, an anchor from another parent refused, slots holding only that parent's tasks): none. Every `TestMoveInQueue` row is in the prime's queue.
17. A move revises no entry — `TestMoveInQueue`'s revised assertion on `a`. Pinned.
18. `ListTasksBrief`'s `Queue` after a move — `TestMoveInQueue`. Pinned.
19. CLI `queue` verb:
    - before by handle, after by slug, to first: `stepQueue`. Pinned.
    - `to:"last"` success path (the `queueLast` → `After:true` mapping): none.
    - an integral numeric id as anchor: none. Only the fractional refusal is tested.
    - payload refusals: the `stepQueue` refusal map. Pinned.
    - Use keys: the `TestPayloadUse_MatchesDeclaredKeys` row. Pinned.
20. `list` JSON `queue` key — `stepQueue`. Pinned.
21. `list --text` `q<n>` column, board-file Queue column and board.html "queue place": human-read output, exempt.
22. View JSON `queue` key (`ViewEntry.Queue`), which board.html reads: none. `view_test.go` has no `Queue` assertion.
23. `released` merged as a replay field (`replayFields` row): none. `TestFabricReplay` has per-field rows for `beam_color` (replay_test.go:584) and `record_body_sha256` (:797), but none for `released`.

**Findings**
- **MEDIUM, design** — `internal/boardengine/replay.go:219`. The new `released` replay field has no test: a stamp change that lands, or a concurrent move or release on origin reported lost, would break silently.
  - Evidence: `TestFabricReplay` (internal/boardengine/replay_test.go:205) covers the sibling fields at :584 and :797; a grep of the board tests finds no replay test of `released`.
- **MEDIUM, design** — `internal/boardengine/queue.go:154`. The `!existed || before.Kind != KindTask` branch of `stampReleases` is untested. It is the raddle promote's release in the write that makes the task (board.go:152–153). If it broke, the task would sort by the note's old Created date and jump the queue.
  - Evidence: `TestReleaseStamp` (queue_test.go:370–411) starts every step from an existing draft task.
- **LOW, design** — `internal/boardengine/queue.go:196–212, 237–249, 315–326`. Per-parent scoping of `MoveInQueue` is untested: a move inside a beam's queue, an anchor from another parent refused, and slots limited to the parent.
  - Evidence: `TestMoveInQueue`'s seed (queue_test.go:466–494) files only prime tasks.
- **LOW, design** — `internal/boardengine/queue.go:293`. The `later()` branch where the previous task's stamp is later than now (future-dated or skewed stamps) has no row.
  - Evidence: `LastTakesTheMoveTimeWhenLater` (queue_test.go:509) only reaches the now branch.
- **LOW, design** — `internal/boardengine/queue.go:262`. The "no anchor entry" refusal has no row.
  - Evidence: `TestMoveInQueue`'s refusal rows (queue_test.go:519–525).
- **LOW, design** — `internal/boardengine/rename.go:95` with board.go:159–164. No test shows that renaming a queued task keeps its stamp and place.
  - Evidence: no rename step in `TestReleaseStamp`.
- **LOW, design** — `internal/boardcli/cli.go:107–108, 135–137`. The CLI's `to:"last"` mapping and the integral-id anchor have no success row.
  - Evidence: `stepQueue` rows (verbs_test.go, diff lines 283–285).
- **LOW, design** — `internal/boardengine/view.go:764`. The view JSON `queue` key, which board.html reads, has no assertion.
  - Evidence: no `Queue` in `internal/boardengine/view_test.go`.

**Tool calls**
1. Grepped tests for `released`/`Queue`/replay: to find tests outside the diff that could pin the new behaviours, which the manifest did not list.
2. Grepped the replay test files for a Task field-set test: to check whether a table-wide test covers the new replay field.
3. Grepped `replay_test.go`'s test list and its per-field rows: to confirm sibling output-only fields have replay rows and `released` has none.
4. Grepped other `Released` uses and the view tests: to rule out existing coverage of the promote-release stamp and the view `queue` key.
