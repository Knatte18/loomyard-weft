```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Function and branch list**

- `Parks.Of`
  - Slug not on the board: returns `"", ""`. Correct.
  - Entry with its own park: returns that reason and its own slug. Correct.
  - Front task with no park of its own under a parked project: returns none, as designed. Correct.
  - Member → unparked subproject → parked project: walks up and returns the outer project's park. Correct.
  - Project chain that loops (A→B→A): the visited set stops it and it returns none. Correct.
  - `Project` names a missing slug: breaks out and returns none. Correct.
- `checkParkChanges`
  - Operator (empty strand name): nil. Correct.
  - Orch upserts `parked` on `plain`: kept entry, park differs, refused. Correct.
  - Orch lifts `solo`'s park with `"parked":""`: refused. Correct.
  - Orch removes `solo` (parked, not done): not kept, refused. Correct.
  - Orch removes a done parked entry, or prunes one: skipped. Correct.
  - Orch renames a parked entry: `renameSlug` has already moved the loaded entry to the new slug, so the park matches. Correct.
  - Orch merges with `solo` in the remove list and upserts it again without naming `parked`: the park is carried and matches. Correct.
  - Orch writes a new entry that carries a park: the second loop refuses it. Correct.
  - Orch merges a parked entry into a different surviving slug: the parked entry is removed and not done, so refused. Correct, and this matches the stated design.
- `checkParkedReleases`
  - `SetStatus("solo", nil)`: draft → empty is a release, own park, refused. The message carries `lym board upsert '{"parked":"","slug":"solo"}'`, because `json.Marshal` sorts map keys. Correct.
  - Project release of `area` with a draft member: members are set to empty in memory, the member is under the project's park, the whole write is refused and nothing is saved. Correct.
  - Park lifted and status set to null in one write: `after` carries no park, so it passes. Correct.
  - Park set and status set to null in one write: refused. Correct.
  - Task already released, then parked: not a release, so it passes; dobby holds it instead. Correct.
  - Cancelled run back at an empty status: `releases` is false, so it passes. Correct.
  - Note promoted to a raddle task under a parked project: `before.Kind` is note, so it counts as a release and is refused. Correct.
- `releases` / `stampReleases` refactor: `Queued && (!existed || kind≠task || draft || done)` is the same as the old guard followed by the condition. Behaviour is preserved.
- `liftParkCommand`: the payload is ordered and shell-quoted. Slugs are validated, so they hold no `'`. Correct.
- `normalizeTask` trim: `"  hold  "` is stored as `"hold"`, and `"   "` is stored as `""`, which means no park. Correct.
- `ApplyPatch` with `"parked": null`: unmarshalling into a fresh `Task` leaves `""`, so the park is lifted. This is consistent with `""`. Correct.
- `MergeTasks` park carry:
  - The slug is both upserted and in the remove list, and `parked` is not named: the slug is absent from the projected list, so `NewTask` is used and the injected park restores it. Correct.
  - The payload names `parked`: the payload wins. Correct.
  - The slug is not in the remove list: `ApplyPatch` keeps the existing park. Correct.
  - The carry is injected after `validateUpsertFields`, but `parked` is an allowed key and `UpsertTask` validates again. Correct.
- `merge.go` move: byte-identical to the removed `store.go` code. Correct.
- `replayFields` `parked` row: plain field merge (`Get`/`Set`). Correct as a field.
- `DobbyTasks` `view.Parked`: set only inside the released-task branch, from the board's parks. Correct.
- `bugNotes` `Parked`: covers the note's own park or its project's. Correct.
- `NoteView.bugNote`: a parked note is excluded. Correct.
- `heldByEntry`: `Parked != ""` holds the task. Correct for an ordinary task; see finding 1 for a front task.
- `RenderCompact`:
  - `ParkedBy` empty: nothing appended. Correct.
  - `ParkedBy` equals the slug: appends `parked: <reason>`. Correct.
  - `ParkedBy` is a project: appends `parked by <project>`. Correct.

**Findings**

1. **LOW, design.** Location: `internal/dobbyengine/starts.go:92` (`heldByEntry`), with the start loop at `starts.go:174`.
   An open front task that carries its own park is held, but `openFront` still makes it the worktree's only start candidate. Every other released task in that worktree therefore stays unstarted for as long as the park stands, with no notice.
   Evidence: `starts.go:174-176` narrows the candidates to `[]TaskView{front}` whenever an open front task exists, and `openFront` (`starts.go:73-75`) does not consider holds. `Parks.Of` lets a front task carry its own park (`park.go`, the `current.Parked != ""` branch before the `Front` check).
   An adopt-held front task already stalls a worktree the same way, so this is a narrow edge. Either `openFront` should skip a parked front task, or the stall should be documented beside the front-task rule in `dobbyengine/doc.go`.

No other function or branch gave a wrong result, a swallowed error or inconsistent state.

No throwaway repositories were created.

**Tool calls**

1. Grepped for `ApplyPatch` / `NewTask` / `upsertAllowedKeys` in `boardengine`, to see how a `parked` payload value (including null) decodes into `Task`; the manifest held only the merge body.
2. Grepped `Front` / `heldByEntry` in `dobbyengine/starts.go`, to find how front tasks interact with the new hold; the manifest held only the `heldByEntry` hunk.
3. Read `dobbyengine/starts.go:165-200`, the front-task candidate gating in the start loop, which the diff does not show.
