The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

cmd/lym/main.go:182: line length: // Every event append commits the hub's event record, so its replayer is registered wherever the board's is, before any line is written.
internal/boardcli/cli.go:740: line length: // upsertCommandPayload is the payload of upsert: the task object and the why, which is taken out before the store sees it.
internal/boardengine/board.go:98: line length: // It then moves or removes the decision record files of the entries the write renamed or removed, and renders the outputs.
internal/boardengine/doc.go:464: line length: // A write through the write section that changes an entry appends one event to the hub's event record, `internal/hubevents`.
internal/boardengine/doc.go:465: line length: // It appends under the lock the section holds, after the save and the render: the actor, the net change and the why WithWhy gave.
internal/boardengine/doc.go:468: wrapped break: // The board's pulls and pushes record each local change a Bolt replay lost or refused, under a fresh lock with a bounded wait,
internal/boardengine/doc.go:468: line length: // The board's pulls and pushes record each local change a Bolt replay lost or refused, under a fresh lock with a bounded wait,
internal/boardengine/events.go:31: line length: // RecordIntakeClose records that the session closed issue on GitHub, as completed or as not planned, with its reason as the why.
internal/boardengine/events.go:114: line length: // boardWriteDraft describes the write from loaded to written as one event, and reports false for a write that changed no entry.
internal/boardengine/events_test.go:13: wrapped break: // TestBoardWritesRecordEvents pins one event per write that changes an entry, carrying its actor, net change and why,
internal/fabricengine/bolt.go:140: wrapped break: // The local changes every replay its retries ran lost or refused are recorded in rec, the push's error or not,
internal/hubevents/doc.go:5: wrapped break: // A line holds the event's time in UTC, a unique id, the machine, the actor, the entry's handle and slug when it concerns one,
internal/hubevents/doc.go:5: line length: // A line holds the event's time in UTC, a unique id, the machine, the actor, the entry's handle and slug when it concerns one,
internal/hubevents/doc.go:7: line length: // The actor is a strand's full name, a lym program's name such as `<shortname>:DOBBY`, or `operator` for a call with no strand.
internal/hubevents/doc.go:13: wrapped break: // It stamps each line's time under that lock, so a machine's lines stand in time order,
internal/hubevents/doc.go:17: line length: // The commit goes through fabricengine's commit of a given path list under a held lock, so it never waits on its caller's hold.
internal/hubevents/doc.go:22: line length: // An append that finds a line a day past `report.event_retention_days` drops every line past that bound in the same write.
internal/hubevents/doc.go:23: wrapped break: // A failed append, such as a missing Bolt checkout or the lock still held when the wait runs out, is logged
internal/hubevents/doc.go:29: wrapped break: // It merges a diverged commit by line id: origin's lines, plus the commit's added lines, less the lines the commit pruned,
internal/hubevents/doc.go:29: line length: // It merges a diverged commit by line id: origin's lines, plus the commit's added lines, less the lines the commit pruned,
internal/hubevents/doc.go:38: line length: // The record holds what lym's verbs and programs report; a write made outside lym, such as a hand edit of the board, makes no line.
internal/hubevents/event.go:1: line length: // event.go defines one line of the event record, its JSON form, the record file's place in the Bolt checkout and the span reader.
internal/hubevents/hubevents_test.go:50: wrapped break: // TestRecorderAppends pins the appends of two writers, one holding the board's write lock,
internal/hubevents/record.go:1: line length: // record.go appends events to the record under the board's write lock, prunes it by age and commits the record file alone.
internal/hubevents/record.go:66: line length: // It never fails its caller: a missing Bolt checkout, a lock still held when the wait runs out and a failed write are logged.
internal/hubevents/record.go:76: line length: // AppendHeld appends one line per draft and commits the record file alone, for a caller that holds the board's write lock.
internal/hubevents/record.go:220: line length: // machine returns the machine name the lines carry: the recorder's own, or this machine's, or empty when it does not read.
internal/hubevents/replayer.go:26: wrapped break: // The merged record holds origin's lines, plus the lines the commit added, less the lines the commit pruned,
internal/testkit/boardkit/boardkit.go:25: line length: // InstallReplay registers boardengine.FabricReplay and hubevents.Replayer as fabricengine Bolt replayers, once per process.
