---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-scope
    location: internal/weaverengine/record.go:97
    summary: A Weaver batch waiting on its parent never shows `asks the parent`, because Weaver never writes the waiting status to the batch record, so the two implementers draw the same state differently
    fix: "In `endAttempt` (internal/weaverengine/record.go), when the outcome is `outcomeNeedsParent`, set `in.Record.Status = runplan.DigestStatusWaiting` before `saveRunState` runs. In `runBatch` (internal/weaverengine/run.go), where each new attempt is appended to `st.Attempts` (around line 449), clear the batch record's status when it is `runplan.DigestStatusWaiting`, so the next attempt shows as running again. Checked readers of a Weaver record's `Status`: `doneBatches` (run.go:604) and `runplan`'s `doneCardSlugs` both read terminal `done` only, and `MarkTerminal` overwrites the status when the batch is recorded done, `recordDoneWithoutSpawn` included. Add a row to the existing Weaver needs-parent test that asserts the record's status, if one drives that outcome; unverified which test drives it."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1820
    summary: The batten-overview pane paragraph lists what each run line draws but leaves out the batch lines now drawn under a run at the implementer row
    fix: "In docs/overview.md, after the line `It draws each run it drives once, with its state, stage, time in stage and last pass.`, add one line: `Under a run whose child stands at the implementer row it draws how many batches are done and left, then each batch with its state, its time and its cards.`"
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/cli.go:339
    summary: The `lym beam status` help lists what each run shows but leaves out the batch lines `DobbyLines` now prints under a run at the implementer row
    fix: "In the `Long` help of the status command (internal/beamcli/cli.go), after `last pass and whether it owes a landing notice`, add `, and under a run at the implementer row its batches: how many are done and left, then each batch with its state, its time and its cards`. Keep the rest of the text unchanged."
---

### [LOW] Weaver's waiting batch is not drawn as asking the parent

**Location:** internal/weaverengine/record.go:97

**Issue:** `overviewBatchState` (internal/battencli/overview.go) shows `asks the parent` when a begun, non-terminal record's `Status` is `runplan.DigestStatusWaiting`.
Only Webster's `recordWaiting` (internal/websterengine/waiting.go:27) writes that status.
Weaver records a needs-parent attempt as `outcomeNeedsParent` on the attempt alone (record.go:96-97), and no Weaver code writes a batch record's `Status` except through `MarkTerminal`.
So a Weaver batch that waits on its parent draws as `stopped` once the row stops, while a Webster batch in the same situation draws `asks the parent`.
The board entry asks that both implementers show the batches the same way.
The change description's state list claims `asks the parent` for any batch waiting on an answer.
Three reviewers found this independently: the code-correctness lens, the code-scope lens and the handler.
It is LOW because the line still reads as a stopped batch, and the run's stop record names the parent's step.

### [LOW] Overview pane doc omits the batch lines

**Location:** docs/overview.md:1820

**Issue:** The diff describes the batch lines in the tapestry paragraph (docs/overview.md:835).
The batten-overview pane paragraph, which lists what the pane draws for each run, still names only state, stage, time in stage and last pass (docs/overview.md:1819-1820).
`DobbyLines` now also draws the batch lines under that run (internal/battencli/overviewdobby.go:90-92).

### [LOW] `lym beam status` help omits the batch lines

**Location:** internal/beamcli/cli.go:339

**Issue:** `lym beam status` renders each dobby through `battencli.DobbyLines` (internal/beamcli/cli.go:410), so its lines now carry the batch lines too.
Its `Long` help lists what each run shows and leaves them out.
The batten `overview` help was updated, but this help was not.

## Rejected

- Blast radius `runplan` names less than the diff can break: the timing stamps, `MarkTerminal` and `Progress` all sit in `runplan`, which both implementers embed, and the overview only displays what it reads, so one word naming the shared record module covers the record-side break. The door `one-way` fits the record format change.
- Missing engine tests for the `begunAt`/`endedAt` stamps and the poll wiring: the stamps feed a display only, and a break lands no wrong code, loses no data and corrupts no run state, so the rubric's test-economy rule makes the gap no finding.
- Webster stamps `endedAt` with `time.Now()` rather than an injected clock: PATTERN-test-speed's "Time is injectable" governs intervals a test would wait out, and no test waits on this stamp.
- `progress_test.go` sits in `package runplan` rather than an external test package: it is the package's prevailing convention, with most of its test files internal.
