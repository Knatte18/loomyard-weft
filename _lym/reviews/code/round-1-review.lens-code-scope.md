```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the decision-record goal point it builds.

**Decisions** (the `## Goal` points; the record has no `Added after Discussion` entries):
- G1: a merge's board-write event names the entry each removed slug was folded into.
- G2: the digest puts a removed slug's events under the group of the entry it was folded into.
- G3: a handle shows only for an entry still open on the board, and a gone entry's group is headed by its slug alone.

**Changes → decisions**
- C1 `internal/boardengine/events.go`: adds the `merged <handle> <slug> into <slug>` wording, `MergesInWriteText`, and the event's `Entry` naming the upserted entry → G1 (the parse is what G2 reads).
- C2 `internal/boardengine/board.go`: adds `mergeResult`, wraps the result in `MergeTasks`, and re-reads the entry in the `boardCriticalSectionRollingBack` switch → forced by C1, which needs to know the write is a merge.
- C3 `internal/reportengine/digest.go`: `slugsAfterRenamesAndMerges` follows merges → G2.
- C4 `internal/reportengine/digest.go`: a group gets its handle only from the board and only when the entry is not done; the slug-only group no longer back-fills a handle → G3.
- C5 `events_test.go` and `digest_test.go` → forced by C1, C3 and C4.
- C6 `boardengine/doc.go`, `reportengine/doc.go` and the `DigestGroup`/`ComputeDigest` doc comments → forced by C1, C3 and C4.

**Decisions → changes**
- G1 → C1, C2
- G2 → C3 (relies on C1)
- G3 → C4, with one gap below

**Findings**

1. LOW, class `scope`, `internal/reportengine/digest.go:125-127` (with the `DigestGroup` doc at `digest.go:48-49`)
   - Summary: G3 is only partly built. A group of events that name no slug, and a handle the board no longer holds, is still headed by that handle. G3 says a handle shows only for an entry still open on the board. A handle the board does not hold belongs to an entry that is gone, so this group still shows a gone entry's handle.
   - Evidence: `digest.go:125-127` sets `created.Handle = handle` when `slug == ""`. `digest.go:157` puts such events into `group("", event.Entry.Handle)`. `_lym/landing/summary.md:24` presents this as the writer's own design decision, which no `Added after Discussion` entry records.
   - Fix: decide whether these events join the no-entry group or keep the handle. If they keep it, the parent must record that as a correction, because the goal as written does not allow it.

No change traces to no decision. No `Pattern-Departure:` trailer appears in the range (checked in the `git log` output already in context).

Tool calls: none. I created no throwaway repository.
