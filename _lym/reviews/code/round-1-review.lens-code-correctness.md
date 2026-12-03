```yaml
lens: code-correctness
outcome: reported
```

I ran the code-correctness lens over every function and branch the diff adds or changes. Two findings: one MEDIUM, one LOW.

**Function or branch, the case I ran, and the result**

- **`Board.MergeTasks` and the `mergeResult` wrap (`board.go:390-403`).**
  - Case: `Store.MergeTasks` returns `Task{}, err`. The closure returns `mergeResult{}, err`, `boardCriticalSectionRollingBack` returns at `board.go:151` before any save, and `MergeTasks` returns `Task{}, nil, err`. Correct, and no state is left behind.
  - Case: success. `result.(mergeResult).task` is safe because `writeReportingSiblings` passes the result through unchanged (`siblings.go:119-133`). Correct.
- **Re-read in the `boardCriticalSectionRollingBack` switch (`board.go:197-199`).**
  - Case: a new upserted slug `merged-task`. `assignHandles` runs at line 179 before the re-read, so `GetTask` returns handle T2. The test pins this as `T2 merged-task`. Correct.
  - Case: `upsert.slug` is also a removed slug (`queue_test.go:84`, `a` into itself). The entry is still in the store, so the re-read finds it. Correct.
- **Other callers.** No remaining type assertion of `Task` on a merge result: `boardcli/cli.go:1273` takes the returned `Task`. Correct.
- **`MergesInWriteText` (`events.go:48-64`).**
  - Empty text: `Split` gives `[""]`, no `merged ` prefix, so it returns `nil, ""`. Correct.
  - Removed entry with an empty handle: the writer emits `merged  slug into x` with two spaces. `Fields` gives `[slug]`, so it returns `[slug], x`. Correct.
  - Several removed entries: `created T2 x (task); merged B1 a into x; merged B2 b into x` gives `[a b], x`. Correct.
  - Text mixing a rename part and merge parts: a merge write never yields `RenameResult`, so the writer never emits both. Neither parser misreads the other's part. Correct.
  - A slug containing a space, ` into ` or `; `: wrong result (finding 2).
- **`boardWriteDraft`, the merge removal part (`events.go:208-209`).**
  - Case: remove `[my-note]`, upsert new `merged-task`. Text is `created T2 merged-task (task); merged B1 my-note into merged-task`. Correct.
  - Case: the upserted slug is in `removeSlugs`. That slug is in `after`, so it gets no merge part. Correct.
  - Case: a removed slug the board does not hold (`ghost`). It is not in `loaded`, so it gets no part. Correct.
- **`boardWriteDraft`, the `case isMerge` entry choice (`events.go:221-226`).**
  - Case: a merge with entries removed. The entry is the upserted one. Correct.
  - Case: `MergeTasks(nil, {"slug":"hi", <no change>}, &MergeStatusUpdate{Selector:"lo", Status:"active"})`. The parts are only `changed T? lo: status …`, and `touched` is `[lo]`. The event names `hi` anyway. Before the diff it named `lo`. Wrong (finding 1).
- **`slugsAfterRenamesAndMerges` (`digest.go:175-213`).**
  - Merge A into E, then a later rename E to F. The backward walk sets `renamedTo[E]=F`, then the merge sets `renamedTo[A]=F`. Correct.
  - Merge A into E, then a later merge of E into G. `renamedTo[E]=G`, then `renamedTo[A]=G`. Correct.
  - Merge into E, E renamed to F, then F merged into G. Rename gives `renamedTo[E]=G` and deletes F, then `renamedTo[A]=G`. Correct.
  - Merge where the upserted slug is also removed: that slug is absent from `merged`, so no self-link. Correct.
  - Removed slug A re-created later and renamed A to Z. Events after the merge map to Z. At the merge, `renamedTo[A]` is overwritten to E, so earlier events map to E. Correct.
  - Empty event list: returns an empty slice. Correct.
  - Gap: the merge branch does not delete `renamedTo[into]`, as the rename branch does with `to`. The merge text cannot say whether E existed before, and the plain create path has the same limit before the diff. Not a defect of this diff.
- **The `group` closure in `ComputeDigest` (`digest.go:115-136`).**
  - Slug on the board and open: the handle comes from the board. Correct.
  - Done entry (`beta`): handle empty, title and run kept. Correct.
  - Slug not on the board (`gone`): handle empty. Correct.
  - Slug `""` with a handle not on the board: handle-only group headed by that handle. Correct.
  - An existing group no longer back-fills `Handle`. The handle is now set only from the board, so nothing is lost. Correct.
- **Rendering.** `digestmarkdown.go:27` trims the joined `Handle` and `Slug`, so an empty handle gives a slug-only heading. Correct.

**Findings**

1. MEDIUM · design · `internal/boardengine/events.go:221-223`. Every `MergeTasks` write now names the upserted entry as the event's entry, even when the merge removed nothing and changed only another entry through `set_status`.
   - Example: `MergeTasks(nil, {slug: hi}, set_status lo)`. Before the diff the event named `lo`, the one touched entry. Now it names `hi`, so the digest files `lo`'s status change in `hi`'s group.
   - The same happens when the upsert changes nothing and only `set_status` touched another entry.
   - Fix: take the merge entry only when the write removed at least one entry, and otherwise fall through to `len(touched) == 1`.
   - Evidence: `events.go:206-226`, `board.go:390-394`, and the merge verb's `set_status` at `boardcli/cli.go:1247-1273`.
2. LOW · design · `internal/boardengine/events.go:54-61`. `MergesInWriteText` misreads a slug containing whitespace, ` into ` or `; `.
   - A note slug `my note` is read back as `note`.
   - A target containing ` into ` is cut short at that separator.
   - I found no slug rule that rejects whitespace. `ValidateEntrySlug` checks only length and the root reservation (`task.go:475-497`), and `checkNewSlugs` skips notes (`slugrule.go:30`). A grep for whitespace checks on slugs in boardengine and boardcli found none.
   - `RenameInWriteText` shares this exposure from before the diff, so this matters only if notes can carry such slugs.
   - Fix: parse the target with a last-index cut, or document and enforce a slug shape without whitespace.

Tool calls:
1. Grep for the slug shape regexp in boardengine, to find whether a slug rule bounds what `MergesInWriteText` must parse; the context lacked it.
2. Read `task.go:455-500` and grep the `validateSlug` callers, to learn what the slug rules check; the context lacked them.
3. Read the `validateSlug` wiring and `checkNewSlugs`, to see whether note slugs are validated; the context lacked them.
4. Grep for whitespace checks on slugs in task.go, store.go and boardcli, to confirm none exists; the context lacked them.

I created no throwaway repository.
