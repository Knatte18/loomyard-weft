---
round: 1
focus:
  - "internal/reportengine/digest.go `slugsAfterRenamesAndMerges`: the backward walk follows a merged slug to the entry the merge folded it into. Settle whether a later rename of that entry, a merge into an entry a later merge removes, and a merge whose upserted slug is also a removed slug resolve to the final slug."
  - "internal/boardengine/events.go `MergesInWriteText` against `boardWriteDraft`: settle whether the parse reads back every wording the writer emits, including a removed entry with an empty handle, a slug containing spaces or the ` into ` or `; ` separators, and a text mixing a rename part and merge parts."
  - "internal/boardengine/board.go `mergeResult` and the `boardCriticalSectionRollingBack` switch: settle whether the re-read of the upserted entry after the write yields the right slug and handle, and whether any caller of `MergeTasks` or `writeReportingSiblings` still type-asserts the old `Task` result."
  - "internal/reportengine/digest.go group creation: the handle now shows only for an entry open on the board, via `IsDoneStatus`. Settle whether `IsDoneStatus` is the right test for open versus landed or gone, and whether the no-slug handle-only group and an entry with a run but no event keep their handles correctly."
  - "Digest consumers of `DigestGroup.Handle` (the report renderers and any caller that keys or sorts by it): settle whether an empty handle for a gone entry breaks a rendering, a sort or a lookup that assumed one."
  - "Tests in internal/boardengine/events_test.go and internal/reportengine/digest_test.go: settle whether they pin the goal's two cases, a merged note joining its task's group and a reused handle not heading a gone entry's group, with literal expected values and no loosened assertion."
  - "Docs `internal/boardengine/doc.go` and `internal/reportengine/doc.go`: settle whether they match the new wording and behaviour without naming the tooling that wrote the change."
---

Seed focus from the decision record's two fixes: the merge event naming the folded-into entry, and the digest joining merged slugs and dropping gone handles.
