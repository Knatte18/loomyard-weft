---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/boardengine/queue.go#MoveInQueue
    summary: The queue move's session guard admits every slug-free agent that is not the orch, such as the prime dobby's board-tidy agent, though the goal lets only the operator or the orch move a task.
    fix: "In internal/boardengine/taskguard.go add `func isOperatorOrOrchSession(strandName string) bool` that returns true for an empty strandName, and otherwise parses it with `agentname.Parse` and returns `err == nil && agentname.MatchesRole(name.Role, agentname.RoleOrch)` (both already used by IsRunAgentSession in that file). In MoveInQueue replace the `IsRunAgentSession(b.strandName)` check with `!isOperatorOrOrchSession(b.strandName)`, keep the refusal text and its way forward, and update MoveInQueue's doc line, the `# Release queue` paragraph in internal/boardengine/doc.go and the queue command's Long in internal/boardcli/cli.go to say it refuses every agent session but the orch's. Add a TestMoveInQueue row `APrimeAgentSessionIsRefused` with strandName `ly:board-tidy`, and one `AnOrchSessionMoves` with strandName `ly:orch` that succeeds."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/replay_test.go#TestFabricReplay
    summary: The new `released` replay field has no test, so a release or a queue move replayed onto origin, or a clash on the stamp, could break unseen.
    fix: "Add two rows to TestFabricReplay beside the beam_color rows near replay_test.go:575, through a new option such as `withReleased(time.Time)` built like `withBeamColor`: one where only the commit changes `released` and the check asserts origin ends with the commit's stamp, and one where origin and the commit both changed `released` from the base to different values and the check asserts origin keeps its own stamp and the result reports the field lost."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardengine/queue_test.go#TestReleaseStamp
    summary: The stampReleases branch for an entry that was no task or did not exist before the write, the raddle promote's release, has no test.
    fix: "Add to queue_test.go a case that upserts a note with kind note and the sketch label, stores its decision record so it promotes with the raddle recipe (as the existing PromoteTo raddle tests do), sets the clock, promotes it with PromoteTo, and asserts the task's `released` equals that clock time. If the raddle promote fixture is too heavy here, use MergeTasks upserting a new slug with `setStatus` nil instead, asserting the stamp equals the clock time."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/store.go#MergeTasks
    summary: A merge that removes a released task and upserts it again under the same slug drops its release stamp, so it leaves its queue place for its oldest created date.
    fix: "In Store.MergeTasks, after the `upserted, err := s.UpsertTask(upsert)` call, when `upsertedAgain && slices.Contains(removeSlugs, slugStr)` and the removed entry's Released is not zero, set `s.tasks[i].Released` and `upserted.Released` to `removedEntry.Released`, as the keepDiscussed block does for Discussed. Drop the matching design-decision bullet from _lym/landing/summary.md, and add a TestReleaseStamp step that merges the task into itself and asserts the stamp is kept."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/queue.go#queueTime
    summary: A released task with neither a release stamp nor a created date reads the zero time and goes to the head of its queue, ahead of every dated release, and a move next to such a task stamps year-one times that keep sorting first.
    fix: "In compareQueued, sort a task whose queueTime is zero after every task with a non-zero time, ties between undated tasks keeping store order. In queueStamps, read each zero entry of `times` as `now` before placing, so a move never writes a stamp before year two. Add a task with no released and no created to TestQueueOrderAndPositions and assert it sorts after the dated tasks."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/boardengine/queue.go#checkMovable
    summary: The refusal of an entry that is not queued always names the draft release as the way forward, which is wrong for a note (promote) and for a task with a run or done status.
    fix: "In checkMovable, choose the way forward by the entry: a non-task names `lym board promote '{\"slug\":\"<slug>\"}'`; a draft keeps the `set-status ... null` release; any other status says the task takes a queue place again once a release leaves it with no status. Extend TestMoveInQueue's refusals with a note row asserting the promote way forward."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:253
    summary: The board skill, which documents the board verbs and the list --text columns, names neither `lym board queue`, the `queue` field nor the `q<n>` column, and its line 253 says a waiting row ends with `after`, which a queued row no longer does.
    fix: "In plugins/ly/skills/board/SKILL.md add a short section for `lym board queue` with its two example payloads from the command's Long and the rule that only the operator, or the orch on the operator's word, moves a task; mention `queue` beside `parent_beam` near lines 27-29 and the `q<n>` column with the list --text examples near lines 170-178; and reword line 253 so a waiting row shows `after` and the slugs, followed by `q<n>` for a released task. In contracts/orchrole/orch-role.md near line 40, add that the orch moves a released task with `lym board queue` only on the operator's word."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/boardengine/queue_test.go#TestMoveInQueue
    summary: TestMoveInQueue leaves the per-parent scoping, the last-place branch where the previous stamp is later than now, the absent-anchor refusal and a rename keeping the stamp without a row.
    fix: "Add rows to TestMoveInQueue: a beam project with two member tasks, a move inside the beam's queue whose returned slots hold only the beam's tasks, and a move of a prime task naming a beam member as anchor refused with `does not stand in the release queue`; `last` after a task whose stamp lies past now, asserting the moved stamp is that stamp plus one second; and an absent anchor refused with `no anchor entry`. Add a TestReleaseStamp step that renames the released task and asserts its stamp is unchanged under the new slug."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/boardcli/verbs_test.go#stepQueue
    summary: The queue verb's `to` last mapping and an integral numeric id anchor have no success row.
    fix: "Add two rows to stepQueue's tests table: `{\"slug\":\"first\",\"to\":\"last\"}`, with the queue it leaves, and a payload naming its anchor by numeric id, such as `{\"slug\":\"second\",\"before\":1}`, with the queue it leaves; read each want from the queue the earlier rows leave."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger says an older binary's kept `released` keys do no harm, but on a hub with mixed binaries an older binary's release writes no stamp and keeps a stale one, so the task's queue place is wrong.
    fix: "In the summary's Merge danger section, replace the no-harm sentence with one that says what happens on a hub where a machine runs an older binary: it keeps `released` as an unknown key, so a task it re-releases keeps its old stamp and place, and a task it releases with none sorts by its created date until a newer binary writes a release."
  - id: F11
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/queue.go#queueStamps
    summary: A move to last when the previous task was stamped in the current second stamps one second past now, so a release later in that second sorts ahead of the moved task.
    fix: "Leave the placement as it is and add one line to queueStamps' doc comment saying a move to last may stamp up to one second past now when the task before it is that recent; no code change is needed for a one-second window."
---

The diff makes the change the board entry asks for.
Released tasks carry a release stamp, the queue orders them front first and then oldest release first, and dobby reads the board in that order.
`lym board list`, the text listing, the board files and the viewer show each task's place, and `lym board queue` moves a task by rewriting stamps alone.
No finding blocks, and every PATTERN constraint the diff touches holds.

### [MEDIUM] The queue move admits agents other than the orch

**Location:** `internal/boardengine/queue.go#MoveInQueue`

**Issue:** `MoveInQueue` refuses only `IsRunAgentSession`, which is true only for a name that carries a task slug under a role other than orch (`internal/boardengine/taskguard.go:14-17`).
A prime-level agent's name has no slug: the prime dobby's board-tidy agent runs as `<shortname>:board-tidy` (`internal/dobbyengine/tidy.go:28`, `internal/agentname/agentname.go:3-4`).
Such an agent may therefore reorder the queue.
The goal says the operator, or the orch on the operator's word, can move a task, and the command's Long and the `boardengine` doc both claim only those two order the queue.

### [MEDIUM] The `released` replay field has no test

**Location:** `internal/boardengine/replay_test.go#TestFabricReplay`

**Issue:** `replay.go:219` adds `released` to `replayFields`, which is how a release or a queue move made on one machine reaches origin.
The sibling output-only fields `beam_color` and `record_body_sha256` have replay rows, but no row exercises `released` landing or clashing.

### [MEDIUM] The release stamp of a new task or a promoted note is untested

**Location:** `internal/boardengine/queue_test.go#TestReleaseStamp`

**Issue:** `stampReleases` stamps a task when the loaded board held no task of that slug (`queue.go:154`, `!existed || before.Kind != KindTask`).
That branch carries the raddle promote's release in the write that makes the task (`board.go:148-154`).
Every step of `TestReleaseStamp` starts from an existing draft, so breaking the branch would leave a promoted Sketch sorted by the note's old created date, and no test would fail.

### [LOW] A merge into the same slug drops the release stamp

**Location:** `internal/boardengine/store.go#MergeTasks`

**Issue:** A merge that removes a released task and upserts it again under the same slug rebuilds it with `NewTask` (`store.go:1321`), so `Released` is zero.
`stampReleases` leaves it unstamped, because the loaded entry was a task that was neither a draft nor done.
The task then sorts by the oldest created date of the merged entries (`store.go:1329`), so it leaves its queue place.
The merge already carries `Discussed` and `RecordBodySHA256` across the same remove-and-upsert (`store.go:1348-1366`).
The change description lists the loss as a design decision, but the goal asks that a task keep its place.

### [LOW] An undated released task jumps to the head of its queue

**Location:** `internal/boardengine/queue.go#queueTime`

**Issue:** `queueTime` falls back to `Created`, and an existing entry with no `Created` keeps none (`dates.go:24`).
Such a task reads the zero time, so `QueueOrder` puts it ahead of every dated release, where before it started in store order.
A move placed next to it computes stamps from the zero time, for instance `zero + 1s` (`queue.go:291-296`).
The non-zero year-one stamp that results keeps sorting ahead of every dated task.

### [LOW] The refusal for an entry that is not queued names the wrong way forward

**Location:** `internal/boardengine/queue.go#checkMovable`

**Issue:** The refusal always says to release a draft with `set-status ... null` (`queue.go:227-228`).
For a note, the step that applies is a promote.
For a running or done task, the step it names is wrong.

### [LOW] The board skill does not document the queue

**Location:** `plugins/ly/skills/board/SKILL.md:253`

**Issue:** The skill describes the other board verbs, `parent_beam` and the list --text columns, but says nothing of `lym board queue`, the `queue` field or the `q<n>` column.
Line 253 says a waiting row ends with `after`, while `RenderCompact` now puts `q<n>` after it (`internal/boardcli/text.go`).
The orch role (`contracts/orchrole/orch-role.md:40`), which the goal names as the one who moves a task on the operator's word, does not mention the verb either.

### [LOW] Rows missing from TestMoveInQueue

**Location:** `internal/boardengine/queue_test.go#TestMoveInQueue`

**Issue:** Every row works in the prime's queue (`queue_test.go:466-494`).
No row covers any of these:
- the per-parent scoping in `parentQueue` and `queueSlots`;
- the branch of `later()` where the previous stamp is past now (`queue.go:293`);
- the `no anchor entry` refusal (`queue.go:262`);
- a rename of a queued task, which keeps its stamp only because `loaded` is renamed before `stampReleases` runs (`board.go:159-164`).

### [LOW] Rows missing from the CLI queue step

**Location:** `internal/boardcli/verbs_test.go#stepQueue`

**Issue:** The `to` value `last`, which maps to `QueuePlace{After: true}` (`cli.go:107-108`), and an integral numeric id read by `anchorSelector` (`cli.go:135-137`) are never run on a path that succeeds.

### [LOW] The Merge danger understates the effect of mixed binaries

**Location:** `_lym/landing/summary.md`

**Issue:** `Task` keeps unknown keys, so an older binary keeps `released` in place.
An older binary runs no `stampReleases`, however.
A task it re-releases from draft or done keeps its old stamp and old place, and a task it releases with no stamp sorts by its created date.
"They do no harm" is therefore not borne out on a hub where machines run different binaries.
The one-way door and the board blast radius stand.

### [NIT] A move to last can stamp past now

**Location:** `internal/boardengine/queue.go#queueStamps`

**Issue:** `later(times[at-1]+1s, now)` stamps `now + 1s` when the task before was stamped in the current second.
A release later in that same second then sorts ahead of the moved task.

## Rejected

- The dobby fingerprint changes when a move rewrites a stamp (code-affected-set finding 1). The fingerprint is meant to change whenever the entry does (`dobbyengine/starts.go:44`), and the cost is one early retry of a refused start.
- The view JSON `queue` key has no test (code-tests). Only the viewer page reads it, a human-read surface where a wrong place shows at once.
- Overlapping moves on two machines merge to an order neither machine made (code-correctness finding 4, second half). The replay merges each entry's field on its own and reports a clash as lost, and the result stays sorted. That is the stated design choice of a per-entry stamp, not a defect of this diff.
- Code-scope found no unrequested change and no goal point left unbuilt; the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is owed.

Focus verdicts, all driven:
- The stamp on each write path: see F4 for merge. Rename, promote, upsert-batch and owner write are correct, and replay is covered by F2 and F10.
- Placements: see F5 and F11. Ties, adjacent seconds and later releases sort as asked.
- Parent scoping matches dobby's filter. `hubgeom.ParentOf` falls back to `ParentBeam` for a task with no origin record, and that is the set `QueuePositions` and `parentQueue` count.
- Replay and merge: see F2, F10 and the rejected overlap item.
- Who may move: see F1.
- Surfaces and docs: every board surface shows the place, and the skill gap is F7.
- The change description: see F10.
