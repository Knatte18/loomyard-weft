```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guard and claim about existing code in the round-2 decision record.

**Claims attacked**
- D5 release clause ("may release the task it creates, by a null status… the board passes that task's slug to `applyDraftRule` as released"): **broken**. See B1.
- D4 "leave a task in any other project draft" and the arbiter's release test, under D5's mechanism: **broken**. See B1.
- D5 boardengine pass row "a single-note upsert to a draft darn task in a live project… pass": **broken**. See B1.
- D6 "the line's level, which the dobby read with `Triage.Level` at the start": **broken**. See B2.
- D6/D7 "a skip the orch clears later finds the note seen and not held, and `postTriage` lists it on the next line": **broken** when the skip is cleared while the agent is still in flight. See B3.
- D5 create-write allow-list covers every change a note-to-task write makes on its own: **broken** for `triage_skip`. See B4.
- D5 "`replayFields` holds no `created`": held (`internal/boardengine/replay.go:190-192`).
- D5 "the changes a merge makes by themselves pass" (`issues` via `carriedIssues`, `order` via `mergeOrders`, `priority` cleared, `released` via `stampReleases`): held (`internal/boardengine/store.go:1252,1313`; `queue.go:81-100`).
- D5 "no task the triage strand creates carries `outsider_text`" with removed notes checked: held. `anyOutsiderText` covers the kept and removed slugs (`store.go:1275`), and an intake fold cannot reach a task (`intakeguard.go:156-162`).
- D1 Bound "orch writes first → D5 refuses, agent reports `gone`": held, including the case where the orch removes the note outright. An upsert of that slug then creates an entry loaded as no note, which D5 refuses.
- D1 Bound "one agent per dobby keeps two agents from bundling the same notes": held. A note that moves to another beam mid-flight can be listed by two dobbies, but the board write lock and D5's "loaded as a note" rule refuse the second write.
- D6 "the settle with no slug and the worktree as beam is in the report flush's scope": held (`internal/dobbyengine/reportflush.go:195-200`).
- D5 "a strand the record does not name writes nothing" across a deadline conclusion: held. The guard reads the record under the write lock.

**Findings**

**B1 — BLOCKING, design, `_lym/discussion/decision-record.md:131-133`**
- **Summary:** D5's release cannot tell "release by a null status" from "status left alone", because a note loaded for a create write already has a nil status.
- **Counterexample:** a listed note in a live project is merged into a darn task with no `set_status`. The status stays nil. Under D5 the board passes the slug as released and the guard refuses the write, which breaks D4's "leave it draft" and the D5 pass row.
- The same holds for a task in no project whose depends_on test names a running task: it is released unless the agent writes `"status":"draft"`. The record never tells the agent to write that, so the arbiter's release test fails silently.
- **Evidence:** `internal/boardengine/task.go:537,544` (a new entry is kind note with a nil status); `draft.go:34` (`IsEmptyStatus` treats nil as empty); `board.go:159-177` (the board sees only the store after the write, not the payload).
- **Fix:** name the signal. Either the agent writes `"status":"draft"` explicitly for a task it leaves draft, and the board passes as released only a created task left with an empty status, or the board reads whether the payload or `set_status` named a null status. Add both cases to the boardengine acceptance rows.

**B2 — MEDIUM, design, `_lym/discussion/decision-record.md:154`**
- **Summary:** `Triage.Level` reads the dobby's own worktree level, not the line's level. A line is stamped with its notes' chain level.
- **Counterexample:** the dobby's beam is at `halts` and a project under it is at `full`. A full line starts the agent, `Triage.Level` reads `halts`, and the settle's orch-wake decision runs at the wrong level, so it is never batched.
- **Evidence:** `internal/dobbyengine/triage.go:36-37` (`Level` reads the dobby's own worktree); `triage.go:315-330` (lines are grouped by `note.Level`).
- **Fix:** keep the line's level from `postTriage`'s per-level loop in the in-flight state, which is always `full` for a started agent, and drop the `Triage.Level` source.

**B3 — LOW, design, `_lym/discussion/decision-record.md:158-160`**
- **Summary:** a skip cleared while the agent is still in flight puts the note in the held set permanently.
- **Counterexample:** the agent skips N. The next tick records N as read but not covered. The operator clears N's skip before the conclusion. On the following tick N is covered, not yet seen (that waits for the conclusion), and was read uncovered last tick, so `advanceTriage` holds it. Adding N to the seen set at the conclusion does not remove the hold, and `postTriage` skips held notes.
- **Evidence:** `internal/dobbyengine/triage.go:184-191,302`.
- **Fix:** at the conclusion, also drop the listing's notes from the held set, or state that a skip cleared during flight returns only through the orch's sweep.

**B4 — LOW, design, `_lym/discussion/decision-record.md:120-121,134`**
- **Summary:** a kept note whose `triage_skip` was set after the listing cannot become a task through the guard.
- **Mechanism:** `normalizeTask` clears `triage_skip` on any entry that becomes a task. `triage_skip` is a replay field that is not in the create-write allow-list, so the write is refused with the generic way forward. D4's read step does not tell the agent to skip such a note, and D5 does not require the kept note's loaded `triage_skip` to be empty.
- **Evidence:** `internal/boardengine/task.go:368-371`; `replay.go` `TriageSkipKey` field.
- **Fix:** add "or now carries a `triage_skip`" to D4's skip step, and have D5 refuse such a note with the way forward to report it `waits`.

Tool calls:
1. Grepped `NewTask`'s default kind and status in `internal/boardengine/task.go`, plus piecer strand naming. My context did not show whether a loaded note's status is nil.

No throwaway repositories created.
