```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Function / branch — case run — result**

- `stampFiledBy` (`internal/boardengine/taskguard.go:22-37`):
  - **Run agent `ly:some-task:webster` adds note `finding`:** `existed` lacks it, so it gets `FiledBy="some-task"`. Correct.
  - **Same agent edits existing note `idea`:** `existed` holds it, so it is not stamped. Correct.
  - **Run agent renames a note:** `renameSlug` rewrites `loaded` first (`board.go:213-215`), so the new slug is found in `existed` and nothing is stamped. Correct.
  - **Run agent promotes a note:** the entry already existed and its kind is no longer note, so nothing is stamped. Correct.
  - **Orch `ly:some-task:orch`, operator `""`, piecer `ly:piecer`:** `IsRunAgentSession` is false, so it returns early. Correct.
  - **Strand of another hub's run that owns this board as a sandbox, e.g. `zz:foo:webster`:** stamps `foo` as `filed_by`, though `foo` is a slug from another board (see finding 2).
- `filingRunInFlight` (`internal/beamcli/dobbytriage.go:80-86`):
  - **`FiledBy` empty:** false. Correct.
  - **Filer missing from the board:** index is -1, so false. Correct.
  - **Filer status nil, `draft` (cancelled) or `done` (landed):** `IsRunStatus` is false. Correct.
  - **Filer status `running · Darn-Write`:** true. Correct.
  - **Filer is a beam (a project with the beam flag, `runlock.go:74`):** the `Kind == KindTask` check gives false. That is intended, but a beam project's own run never holds its notes (see finding 3).
- `NoteView.waitsForItsRun` (`internal/dobbyengine/triage.go:84-87`):
  - **ChainUnread note (zero Triage, `BatchMin` 0):** cadence is not batch, so false. Correct.
  - **Batch note, run in flight, created at 0:30, `BatchMin` 60:** waits through the tick at minute 60 and is released at minute 61. Correct.
  - **Immediate note, run in flight:** false, so it is listed at once, as designed.
- `triageLineGoes` (`internal/dobbyengine/triage.go:242-265`):
  - **`fresh` empty:** false. Correct.
  - **One batch note 5.5 min old, `QuietMin` 5:** `batch` and `quiet` are true, so it sends. Correct.
  - **Notes 8.5 and 4.5 min old:** `quiet` is false, `BatchMin` is not reached and the count (10) is not reached, so no line. Correct.
  - **Immediate and batch notes mixed:** the immediate note sends at once. Correct.
  - **Only notes with no batch cadence:** `batch` stays false, so the quiet branch does not fire. Correct.
  - **`BatchMin` below `QuietMin` (3 vs 5):** the cap fires first. Correct.
  - **`owed` set, fresh note 1 min old:** sends. This matches the old behaviour.
- `postTriage` filter (`internal/dobbyengine/triage.go:435`):
  - **Waiting note, not seen:** skipped from `listed`, `fresh` and `due`. When the run ends it becomes fresh with an old `Created`, so the quiet test passes at once and a line goes the same tick. Correct per the record.
  - **`LineOwed` set while only waiting notes stand:** `fresh` is empty, no line goes, and `LineOwed` clears (`triage.go:493`). This matches the documented rule that the owed flag clears on a tick with no fresh note.
  - **Note already seen whose filer is relaunched (status becomes a run status again before the cap):** the note drops out of `listed`, so later lines omit it, but it stays in Seen and is never re-sent as fresh. This is harmless.
  - **`advanceTriage` and `recordedTick`:** they read `reading.Notes` without the wait filter. A waiting note therefore keeps its Seen and Held membership, and is held at the first triage or in a gap like any other note. Consistent.
- `LookupTriage` and `checkTriageValue` (`internal/dobbyengine/triagesetting.go`):
  - **`triage_quiet_min: 0`:** `least` is 1, so it is refused with "a whole number of at least 1". Correct.
  - **`triage_quiet_min` as JSON `float64(3)`:** `wholeNumber` reads it as 3. Correct.
  - **Key unset:** the template gives 5. Correct.
- Tests, worked by hand:
  - **`BatchWaitsForAQuietPeriod`:** `second` (created at 3:30) has waited 5.5 min at the tick at minute 9, so the line goes then. Correct.
  - **`ABurstThatNeverGoesQuietGoesAtItsCap`:** the largest gap between notes is 4 min, under the quiet period of 5. `n0` has waited 60.5 min at the tick at minute 61 and `n15` was created at 60:30, so the single line lists `n0` through `n15`. Correct.
  - **`ANoteOfARunInFlightWaitsForTheRunOrItsCap`:** the lines go at ticks 6, 7 and 61, as asserted. Correct.

**Findings**

1. **MEDIUM — design** — `internal/dobbyengine/triage.go:84-87` and `internal/beamcli/dobbytriage.go:80-86`.
   A run that halts or is paused keeps its run status, so its notes are held until `beam.triage_batch_min`. The record says they wait only until the run "lands, stops or is cancelled".
   The code releases a note only when the filer's status stops being a run status: landed gives `done`, a cancel gives `draft` (`internal/pairteardown/claim.go:108-113`).
   A halted run keeps its run status (`docs/overview.md:2369`, `internal/dobbyengine/doc.go:898`), so a run that stops and waits for the operator holds its follow-up notes until the cap.
   On this hub the cap is 15 minutes (`_bolt/_lym/config/beam.yaml:11`); at the template default it is 240.

2. **LOW — design** — `internal/boardengine/taskguard.go:100-112`.
   `stampFiledBy` stamps the slug of any strand `IsRunAgentSession` accepts, including a run of another hub that owns this board as a sandbox (`taskguard_test.go` sandbox rows).
   It does not check that the strand's shortname is this hub's. That slug names a task on another board, so `filingRunInFlight` can match an unrelated local task of the same slug. While that task holds a run status, the note is held up to the cap.

3. **LOW — design** — `internal/beamcli/dobbytriage.go:85`.
   The `Kind == KindTask` check means a note that an agent of a beam project's own run files never waits for that run. Beam entries are projects with the beam flag and do carry run statuses (`internal/boardengine/runlock.go:74,89`).
   The check also keeps notes from the beam's own dobby, triage agent and answerer (same slug) from waiting on it, so this looks like a deliberate trade-off. But a beam run's follow-up notes are not batched, as the record asks for notes "filed by a run".

I created no throwaway repository.

Tool calls:
1. `internal/boardengine/board.go:170-235` and a grep for where role constants are used: to see what `loaded` holds before `stampFiledBy` runs, how rename and promote affect it, and how triage-agent strands are named. My context had only the one-line hunk.
2. A grep of `internal/boardengine` for the beam entry kind: to settle whether the `Kind == KindTask` check excludes beams. My context lacked the beam entry kind.
