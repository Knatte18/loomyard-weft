---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/events.go:221
    summary: Every MergeTasks write now names the upserted entry as its event's entry, even a merge that removed nothing and changed only another entry through set_status, so the digest files that entry's change under the wrong group
    fix: "In boardWriteDraft (internal/boardengine/events.go), count the entries the loop over loaded removes (for example a `removed := 0` incremented beside `touched = append(touched, task)` at line 213), and change `case isMerge:` at line 222 to `case isMerge && removed > 0:`, so a merge that removed nothing falls through to `case len(touched) == 1:` as before the diff. Update the doc comment at line 171 to say a merge that removed entries names the entry it upserted. Optionally add one row to TestBoardWritesRecordEvents: a MergeTasks(nil, {slug of an existing unchanged entry}, &MergeStatusUpdate{Selector: other entry, Status: ...}) whose event names the other entry; unverified that such a row fails on the current code without running it."
  - id: F2
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/reportengine/digest.go:125
    summary: Events naming no slug and a handle the board no longer holds still form a group headed by that gone handle, which the goal's 'show a handle only for an entry still open on the board' rules out, and which merges the events of every gone entry that held that handle into one group
    fix: "In ComputeDigest (internal/reportengine/digest.go), file an event whose slug stays empty after the slugOfHandle lookup in the noEntry group: drop the `case event.Entry.Handle != \"\":` branch at line 156, and drop the `if slug == \"\" { created.Handle = handle }` lines 125-127 from the group closure, so Handle is set from the board alone. Remove the exception sentences at digest.go:48-49 from the DigestGroup doc, and the matching bullet in _lym/landing/summary.md's Design decisions. Check TestComputeDigest for an event with a handle and no slug the board does not hold and move its expected event to wantNoEntry; unverified whether the test holds such an event."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/events.go:56
    summary: MergesInWriteText takes the last whitespace field of the removed entry's part as its slug, so a note slug holding a space, which no slug rule rejects, is read back truncated and its events are not joined to the entry it was merged into
    fix: "In MergesInWriteText (internal/boardengine/events.go:55-60), read the slug as everything after the handle instead of the last field: TrimSpace `named`, cut its first space-separated field, and drop that field only when ParseHandle (exported in package boardengine, store.go) accepts it; append the trimmed remainder, or the whole trimmed `named` when the first field is no handle. Leave the ` into ` and `; ` separators as they are, since RenameInWriteText shares them."
---

The diff makes both changes the goal asks for.
A merge's board-write event now words each removed entry as merged into the upserted entry.
The digest follows such a slug to that entry, after any later rename or merge, and heads a done or gone entry's group by its slug alone.
The `mergeResult` re-read yields the upserted entry's assigned handle, and no caller still asserts a `Task` result from the write section.
`TestBoardWritesRecordEvents` and `TestComputeDigest` pin the goal's two cases with literal values and loosen no assertion.
The docs match the new behaviour and name no tooling.
Both commits carry a `Root-Cause:` trailer naming the defect they remove.
The `one-way` door and `report` blast radius in the change description fit a change to pushed event wording.

### [MEDIUM] A merge that removed nothing names the upserted entry

**Location:** `internal/boardengine/events.go:221`

**Issue:** `case isMerge:` names the upserted entry for every `MergeTasks` write.
The merge verb takes an optional `set_status` on any entry (`internal/boardcli/cli.go:1247-1273`), and `removeSlugs` may be empty.
For `MergeTasks(nil, {slug: hi}, set_status lo)` where `hi` is unchanged, the event's only part is `changed … lo: status …`.
Before the diff it named `lo`, the one touched entry, and now it names `hi`.
The digest groups by the event's slug, so `lo`'s status change shows in `hi`'s group.

### [LOW] A gone handle still heads the no-slug group

**Location:** `internal/reportengine/digest.go:125`

**Issue:** The group closure sets `Handle` from the event when the slug is empty, and `ComputeDigest` sends events naming a handle the board does not hold there (`digest.go:156-157`).
A handle the board does not hold belongs to a gone entry, and the goal shows a handle only for an entry still open on the board.
Since handles are given out again, such a group can also join events of different gone entries that held the same handle, which is the confusion the goal reports.
The change description presents this exception as the writer's own design decision, and the record does not license it.

### [LOW] A slug holding a space is read back truncated

**Location:** `internal/boardengine/events.go:56`

**Issue:** `MergesInWriteText` keeps `fields[len(fields)-1]` of `<handle> <slug>`.
Note slugs skip the slug rule (`checkNewSlugs`), and `ValidateEntrySlug` checks only length and the root reservation, so a note slug such as `my note` can exist.
Its merge part reads back as `note`, and the digest leaves that note's earlier events in a group of their own, the case the goal fixes.

## Rejected

- Missing test for a merged slug followed through a later rename or merge (code-tests lens list): a report grouping lands no wrong code and loses no data, so the rubric raises no finding.
- The merge branch of `slugsAfterRenamesAndMerges` not deleting `renamedTo[into]` the way the rename branch deletes `to` (code-correctness lens list): the merge text cannot tell whether the target existed before, and the lens itself judged it no defect of this diff.
