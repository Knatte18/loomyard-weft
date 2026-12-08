```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**List**

- `fabriccore.CompactionDue`
  - Ran: `found=false` with zero `last`, `last` exactly 24h old, 1h old, and 1h in the future.
  - Correct: due, due, not due, due.
- `fabriccore.ExpiredArchiveTags`
  - Ran: an empty list, a tag exactly at the cut, a tag one second before it, and a negative retention.
  - Correct for every positive retention. A negative retention (see F3) puts the cut in the future and marks every tag expired.
- `fabriccore.DroppableArchiveTags`
  - Ran: a nil `onOrigin` map, a tag origin lacks, and a tag origin holds at another commit.
  - Correct: none dropped, kept, kept.
- `Config.ArchiveTagRetention`
  - Ran: 0, -5, 30 and 200000.
  - 0 and -5 floor to one day. 30 gives 720h.
  - 200000 is wrong: it overflows `time.Duration` to a negative value (F3).
  - In production a missing key reaches 30, because `configengine` fills template keys the merge lacks (`internal/configengine/config.go:195`). Only a test's `Config{}` reaches the one-day floor.
- `housekeepStores`
  - Ran: the auto-gc disable failing, `hubStores` failing, an unreadable stamp, a missing stamp, a due store whose repack fails, a due store whose repack succeeds, and a store not due under a live and under an idle hub.
  - Each path does what its doc says. The stamp's parent directory is created by `state.WriteJSON` (`internal/state/state.go:29-31`).
  - A failed repack writes no stamp and runs no gc --auto, so the next removal retries. That is acceptable.
- `otherPairsLive`
  - Ran: a nil probe, a probe error, an empty answer and a non-empty answer.
  - Correct: false, true, false, true.
- `compactStore`
  - Ran: `othersLive` true and false.
  - The full-gc and geometric argument lists are right.
  - Correctness across days is wrong: prune starves on a hub that is nearly always live (F2).
- `dropExpiredArchiveTags`
  - Ran: `TagRefs` failing, nothing expired, `ls-remote` failing, and an `update-ref` failure.
  - Each is logged, every tag is kept, and the loop goes on.
  - For the code store, `archiveTagNamespaceAt` maps tags into the records namespace (`internal/fabricengine/archive.go:41-65`), so the origin read is right on both stores.
  - Archive tags are lightweight (`gitrepo.CreateTag` runs `git tag name sha`, `internal/gitrepo/refwrites.go:9-13`), so the expected old value in `update-ref -d` is right.
  - Wrong: the date a tag is judged by (F1), and an unbounded network call (F4).
- `runAutoGC`: behaviour unchanged; correct.

**Findings**

**F1 — MEDIUM — design — `internal/fabricengine/housekeeping.go:175`**
A tag created today on an old commit is deleted at the next daily compaction, not after 30 days.
- The tag's date is the committer time of the commit it names (`Dated: ref.Committed`), and `gitrepo.TagRef.Committed` is "that commit's committer time" (`internal/gitrepo/historyreads.go:28-29`).
- Ran: a Remove with no uncommitted records tags a records tip whose last commit is 40 days old. The detached child pushes the tag. The next due compaction finds it expired and held on origin, so it deletes it locally within a day of archiving. The same holds for a discarded task branch whose tip is old.
- This breaks the operator's 30-day local keep. The board asks for the age "read from the tag's own date"; the commit's date is not the tag's date.

**F2 — MEDIUM — design — `internal/fabricengine/housekeeping.go:106-116` and `:143-153`**
On a hub that is nearly always live, unreachable objects are almost never pruned, so the objects of the dropped tags stay.
- Ran: day N, the first removal finds another pair live, so it runs the geometric repack and writes the stamp.
- Every later removal that day is not due. With the hub idle it runs only `gc --auto`, and with the hub live it runs nothing.
- After the geometric repack, `gc --auto` rarely fires: the loose objects are packed and the packs are few. The change description says this itself (summary.md "Design decisions").
- So the full gc with prune runs only on a day whose first due removal happens to find the hub idle. The board's goal of freeing the expired tasks' objects is met only by chance.

**F3 — LOW — design — `internal/fabricengine/config.go:45-47`**
A very large `fabric.archive_tag_retention_days` overflows to a negative duration and expires every local archive tag.
- Ran: 200000 days times 24h is 1.728e19 ns, past `math.MaxInt64` (9.22e18), so the duration wraps negative.
- `ExpiredArchiveTags` (`internal/fabriccore/housekeeping.go:51`) then cuts at `now.Add(-retention)`, which lies in the future, so every tag is expired.
- An operator setting a huge value to mean "keep forever" gets the opposite: every tag origin holds is deleted locally.
- Fix: clamp the days to a ceiling, for example below `math.MaxInt64 / (24h)`, as well as the floor.

**F4 — LOW — design — `internal/fabricengine/housekeeping.go:181`**
Housekeeping adds a network call with no time limit to Remove's foreground path.
- `remoteTagsUnder` calls `ListRemote` without a `Deadline` (`internal/fabricengine/remoteleftover.go:252`).
- Ran: when origin hangs, as with a stalled ssh, the removal blocks until git gives up.
- `originreconcile.go:160` bounds its `ls-remote` with `Deadline: opts.deadline()`. The board asks that no landing wait on housekeeping.

No throwaway repositories created.

Tool calls:
1. `archiveTagNamespaceAt`, tag creation, `Deadline:` uses, `state.WriteJSON` mkdir: needed the code-store namespace, whether tags are lightweight, the deadline precedent and stamp-directory creation; the manifest lacked all four.
2. `state.WriteJSON` body and `configengine` Template mentions: confirmed directory creation and found the `Load` doc.
3. `configengine` `load` doc: confirmed template keys fill a missing key, which settles the zero-value route.
