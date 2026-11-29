```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the board entry and each goal point to the changes that build it.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the four Idea points under `## Goal`:
- G1 — Released tasks form a queue ordered by release time, and dobby starts the oldest ready one first.
- G2 — The board shows each released task's place in the queue.
- G3 — The operator, or the orch on the operator's word, can move a task in the queue.
- G4 — A held task keeps its place: once nothing holds it, it is the next to start and is never sent to the back.

**Changes and what each traces to:**
- C1, the release stamp, traces to G1 and G4. It covers `Task.Released` in `internal/boardengine/task.go:739`, `stampReleases` in `queue.go` and its call at `board.go:164`. It also covers the `released` note on `UpsertPayloadKeys` (`store.go:625`), `scopeChanged`'s exclusion of the stamp (`runlock.go:205-206`), the `released` replay field (`replay.go:219`) and the `boardCriticalSectionRollingBack` doc line (`board.go:85`).
  - The stamp is the release time the queue orders by (G1).
  - Keeping the stamp across a return from a run status lets a task keep its place (G4).
  - The replay field and the scope exclusion follow from adding a stored field that a move rewrites.
- C2, the queue order (`Queued`, `queueTime`, `compareQueued`, `QueueOrder` in `queue.go`), traces to G1 and G4. A held task with an empty status stays `Queued`, so it keeps its place. The created-date fallback follows from entries that were released before the stamp existed.
- C3, dobby's start order (`DobbyTasks` iterating `boardengine.QueueOrder` at `internal/battencli/dobbyreads.go:472`, plus the doc lines in `dobbyengine/doc.go`, `loop.go` and `starts.go`), traces to G1 and G4.
- C4, showing places, traces to G2. It covers `QueuePositions`, `BriefTask.Queue` and its `ListTasksBrief` fill, the `q<n>` column in `boardcli/text.go`, and the `Queue` column with `queueCell` in `render.go`. It also covers `ViewEntry.Queue` (`view.go`), the queue fact in `board.html` and the `list --text` help text in `boardcli/cli.go`.
- C5, the move, traces to G3. It covers `MoveInQueue`, `checkMovable`, `parentQueue`, `moveTarget`, `queueStamps`, `later`, `queueSlots`, `QueuePlace` and `QueueSlot` in `queue.go`. It also covers the `queue` command, `queuePayload`, `queuePlace` and `anchorSelector` in `boardcli/cli.go`, and the session guard through `IsRunAgentSession`.
- C6, package docs (the `# Release queue` section in `boardengine/doc.go` and the `boardcli/doc.go` and `cli.go` header lines), follows from C1–C5.
- C7, tests (`queue_test.go`, `TestDobbyTasks_ComeInReleaseQueueOrder`, `stepQueue` with its `TestCLI` row, and the `payload_test.go` row), follows from C1–C5.

**Goal points and the changes that build them:**
- G1 is built by C1, C2 and C3.
- G2 is built by C4.
- G3 is built by C5. Whether the guard admits exactly the operator and the orch is a correctness question for the other lenses.
- G4 is built by C1, C2 and C3.

**Findings:** none. Every change traces to a goal point or follows from one that does, and every goal point has changes that build it. No `Pattern-Departure:` trailer appears in the range.

Tool calls: none.
