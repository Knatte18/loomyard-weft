```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything outside the touched lines that reads or describes each change, and found three LOW findings.

**Per change, the set found and whether it is covered**

1. **`Task.Released`, the new `released` key in board.json**
   - `taskKeys` is derived by reflection, so the key is known and no longer kept in `Unknown`. Covered.
   - `replayFields` gains the row. Its doc comment lists the fields the replay does not merge, which is still accurate. Covered.
   - `scopeChanged` is read by the run lock and by `stampDates`; its doc is updated. Covered.
   - `UpsertPayloadKeys` doc is updated and the key is refused in a payload. Covered.
   - `DobbyTasks`'s `Fingerprint` hashes the whole `json.Marshal(task)`, so it now changes whenever a stamp changes. Not addressed: Finding 1.
   - Board skill and board-policy skill: nothing describes the field. Finding 2.
2. **`QueueOrder` in `DobbyTasks`**
   - The only production caller is `internal/beamcli/dobbydeps.go:449` (`Deps.Tasks`). It feeds `startReady`, `openFront` and `holdReadyBeam`; only the order of starts and notices changes. Covered.
   - `Deps.Tasks`, the `startReady` doc and the dobbyengine `doc.go` are all updated. Covered.
   - The existing `DobbyTasks` tests look entries up by slug, so the new order breaks none of them. Covered.
3. **`BriefTask.Queue`, read by `list` and `list --text`**
   - `Find` builds its rows through `ListTasksBrief` (store.go:1060), so `find` and `find --text` carry the place too. Covered.
   - `RenderCompact` gains the `q<n>` column. Covered.
   - The boardcli `list` Long and `doc.go` are updated. Covered.
   - The board skill's `list --text` description at SKILL.md:170-178 and :253 does not mention `q<n>`. Finding 2.
4. **`ViewEntry.Queue` and the board-file Queue column**
   - `board.html` reads `entry.queue`. Covered.
   - `view_test.go` holds `ViewEntry` literals; the gate decides whether they still pass, so that is not this lens's call.
   - No test asserts the Ready or layer table columns (searched). Nothing to update.
5. **New verb `lym board queue` (`queuePayload`, CLI Long)**
   - The payload Use-keys test has its row. Covered.
   - The `cmd/lym` clitree walk is the gate's to judge.
   - The boardcli `doc.go` verb list is updated. Covered.
   - Board skill (plugins/ly/skills/board/SKILL.md) and the orch role (contracts/orchrole/orch-role.md:40, the run loop that releases tasks): neither names the verb, though the goal gives the orch the move on the operator's word. Finding 2.
6. **`stampReleases` in the write critical section**
   - Writes that change status outside the section get no stamp:
     - `SetStatusPushed` sets only `done` (loomcli/landingdeps.go:271, runpusher/parentseams.go:222).
     - The owner write sets only the run claim (ownerset.go:280-285).
     - Replay carries the stamp as a field.
   - None of them releases a task. Covered.
7. **Rule documents**
   - No PATTERN changes are declared and none landed. Nothing owed.
   - PATTERN-refusal-way-forward binds only webster, shed and loom, so the new board refusals are not under it.
   - PATTERN-tolerant-records: `Task` keeps unknown keys itself, so an older binary keeps `released`. Covered.
   - Commit messages carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
   - No stencil is changed.

**Findings**

1. **LOW, design.** A queue move changes the fingerprint dobby keys its start backoff on, both for the moved task and for every task the move shifts.
   - Location: `internal/battencli/dobbyreads.go:504-509` (the `Fingerprint` hash).
   - Evidence: `startReady` (`internal/dobbyengine/starts.go:141-147`) clears the start record when the fingerprint differs.
   - Effect: a task whose start was refused, with its backoff running, retries at once after any move that rewrites its stamp, even though its content is unchanged.
2. **LOW, consistency.** The board skill documents every board verb and the `list --text` columns, but not `lym board queue`, the `queue` field or the `q<n>` column. The orch role's run loop does not mention the queue either.
   - Location: `plugins/ly/skills/board/SKILL.md:27-29` and `:170-178`; `contracts/orchrole/orch-role.md:40`.
   - Effect: the orch, which the goal names as the one who moves a task on the operator's word, learns of the verb only from `lym board --help`.
3. **LOW, consistency.** The skill's sentence about how a waiting row ends no longer describes the listing.
   - Location: `plugins/ly/skills/board/SKILL.md:253`, which says `lym board list --text` "ends a waiting entry's row with `after` and the slugs".
   - Evidence: `internal/boardcli/text.go`, where `RenderCompact` now places the `q<n>` column after `after`.

**Tool calls**
- grep of tests for the column header, `ViewEntry` literals, `DobbyTasks` callers and docs naming `board queue`: the manifest held no consumer search for these outputs.
- grep for `Fingerprint` in dobbyreads.go: the manifest did not cover how the fingerprint is computed.
- Read of dobbyreads.go:499-512: the fingerprint body, which the earlier reads stopped short of.
- sed of SKILL.md and orch-role.md passages: the manifest named these docs but had not read their wording.
- grep of `Store.Find`: needed to know whether `find` carries `Queue`.
