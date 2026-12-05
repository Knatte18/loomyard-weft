```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran a concrete input through each function and branch the diff adds or changes, including the failure path of each call.

**Per function or branch: the case I ran, and the result**

- `reportScoped`: board entry for slug `a` with a parent of `beam-x`, the event's `Beam` set to `prime`, prime's dobby. Returns false, which is right when the parent is set. In production, though, `TaskView.Parent` is only filled for released tasks, so a running or done run has parent `""` and the result comes from `Beam` alone. **Not correct (F1).**
- `reportFlush`, nil `Report.Post` or empty mark path: returns early. Correct.
- `reportFlush`, `LoadConfig` fails: returns with nothing logged and no episode opened. **Swallowed error (F3).**
- `reportFlush`, interval not yet passed: returns and leaves the mark alone. Correct.
- `reportFlush`, nothing to list: no post, `Flushed` moves to now, mark written. Correct.
- `reportFlush`, post fails: logs the episode, mark not advanced, next scheduling tick retries. Correct.
- `reportFlush`, post succeeds but the mark write fails: logged, and the next flush lists the same events again. This is a documented trade-off, so correct.
- `readReportMark`, file absent: a fresh mark is made with `Since` and `Flushed` both set to `d.started`, then written. If the write fails, the error goes back and the flush stops at the "mark" episode, then retries. Correct.
- `readReportMark`, file does not decode: made fresh with `Since` set to `d.started`. Correct per its own documentation.
- `unreportedEvents`, `Tasks` error: the whole flush fails with the "read" episode logged. Correct.
- `unreportedEvents`, `Tasks` is nil: parents map is empty, so scope falls back to `Beam`. Correct.
- `unreportedEvents`, a replayed line stamped earlier but after `mark.Since`: `ReadSpan` sorts by time, the id is not in the mark, so it is listed once. Correct.
- `unreportedEvents` pruning of the mark: `held` covers every event since `mark.Since`, which never moves, so only pruned ids leave the mark. Correct.
- `reportMail`, event with no slug: uses its beam as the subject. Empty actor prints `()`, empty why falls back to `What`. Correct.
- `deliversBatched`, unbatchable class (`hand-back`): false. Correct.
- `deliversBatched`, `LoadConfig` fails: false, with the "config" episode logged. Correct.
- `deliversBatched`, key set to `""`: `splitCommaList` returns nothing, so false. Correct.
- `deliversBatched`, nil `Level`, or a `Level` error: `Decide` is asked with unread, which maps to `LevelOff` and the `orch` verdict, so false. Correct.
- `deliversBatched`, run at full with the class listed: the `setting` verdict gives true. Correct.
- `batchEvent`, `RecordEvents` nil: `errNoEventRecorder`, so false and the line is posted. Correct.
- `batchEvent`, append fails on a lock timeout: false, line posted, nothing written to the record. Correct.
- `recordRunEvent`: sets `Beam` to `geom.WorktreeName`. That matches `TaskView.Parent`'s naming, where the prime is named by its worktree name. Correct.
- `settleLandNotices`, batched landing, then `dropLandNotice` fails: the memory stays owed, so the next tick batches again and writes a second batched event with a new id. **The orch gets the landing twice (F4).**
- `settleLandNotices`, run that ended without landing (`Class` is `hand-back`): `deliversBatched` returns false, so the line is posted and recorded as a wake. Correct.
- `settleLandNotices`, memory written by an older binary (`Class` is `""`) for a run that ended without landing: posted, then recorded with class `landing`. **Wrong class (F2).**
- `settleLandNotices`, Sketch line: the `!note.Sketch` check skips batching, so it is posted as a wake. Correct.
- `rememberRuns`: a motif run that landed gets class `landing` and the Sketch flag; a requested run gets `landNoticeClass`. Correct.
- `runNotice` / `deliverRunNotice`: when batched, the key is kept and nothing is posted. When posted, the event is recorded as a wake. When the batch append fails, it falls through to the post. When the post fails, nothing is recorded. Correct.
- `noteHalt`: tagged `hand-back` / `wake`. With a nil recorder the error is dropped and nothing is recorded, same as before. Correct.
- `chaseStall`: tagged `chase` / `wake`, recorded only on a successful post. Correct.
- `hubevents.Recorder.Append`: empty drafts return nil. A missing Bolt checkout, a lock timeout or a write failure is logged and returned. A failed commit returns nil because the line is already on disk. Correct.
- `Event` JSON: a line without the three new keys reads them as empty. They are now known keys, so they no longer land in `Unknown`. Correct.
- `LoadConfig`: `" landing , chase"` is trimmed and refused on `chase`; `""` is accepted; `report_batch_min: 0` is refused. Correct.
- `readLevelOrError`: a read failure becomes an error. Correct.

**Findings**

**F1 — MEDIUM, design**
- Location: `internal/dobbyengine/reportflush.go:154-169` and `:178-183` (`unreportedEvents` / `reportScoped`).
- Summary: the flush's scope lookup by board parent never applies to a run that has started.
  - `parents` is built from `TaskView.Parent`.
  - `DobbyTasks` fills `Parent` only for released tasks whose status is empty (`internal/battencli/dobbyreads.go:717-723`), and the `TaskView` field doc says "read for released tasks" (`internal/dobbyengine/starts.go:45`).
  - So every running or done run maps to `""`, and `reportScoped` scopes it by the event's `beam` field alone.
  - D1 asks for runs "whose parent beam is the dobby's worktree's beam, looked up on the board by the event's slug", with `beam` only as the fallback.
  - A `lym-settle` event about a run under another beam, stamped with this beam, would be mailed by the wrong dobby.
  - `reportflush_test.go` only passes because its harness gives running tasks a `Parent`, which production never does.
- Evidence: `reportflush.go:154-166`, `dobbyreads.go:712-723`, `starts.go:45`, `reportflush_test.go:87-89`.

**F2 — LOW, design**
- Location: `internal/dobbyengine/landnotice.go:196-200` (`settleLandNotices`, wake path).
- Summary: a memory an older binary wrote has `Class` set to `""`, and the code falls back to `ClassLanding`. That applies even when the run ended without landing (`landNoticeLine`'s `!run.Landed` form), so a halted landing is recorded as class `landing`. The added entry says it is always a hand-back. The class could be derived from the run's outcome, or the event left unclassed.
- Evidence: `landnotice.go:196-200`, `landnotice.go:229-230`, `landnotice.go:33-34` (field doc: "A memory an older binary wrote holds none").

**F3 — LOW, design**
- Location: `internal/dobbyengine/reportflush.go:97-99` (`reportFlush`).
- Summary: when `LoadConfig` fails, the flush returns without logging and without opening an episode, so batched events stop being reported and nothing says why. `deliversBatched` logs a config failure only when a new batchable event arrives. The error should go through `d.reportFailures.Fail("config", ...)`.
- Evidence: `reportflush.go:97-99` against `reportflush.go:62-65`.

**F4 — LOW, design**
- Location: `internal/dobbyengine/landnotice.go:185-189` (`settleLandNotices`, batched path).
- Summary: if `dropLandNotice` fails after a successful batched append (it only warns, `landnotice.go:218-221`), the memory stays owed. The next tick appends a second batched `landing` event with a new id, the flush reports both, and the orch reads the landing twice. The wake path has the same retry shape, but there a re-post replaces the unread line by its tag; batched events are separate ids and are never merged.
- Evidence: `landnotice.go:185-189`, `landnotice.go:213-222`, `reportflush.go:166` (mark keyed by id).

**Tool calls**
- `grep` of the `runNotices` / `landNotices` call sites in `dobbyengine` and of `tickBoard.readTasks` in `beamcli/dobbydeps.go`: to confirm the level reads run inside a scheduling tick with a board reading present. The manifest had the tick block but not `readTasks`'s body.

I created no throwaway repository.
