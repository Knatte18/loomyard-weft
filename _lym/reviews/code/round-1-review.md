---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/deadline.go#watchDeadline
    summary: The deadline line's retry spacing runs from the start of an attempt, so a session that stays busy keeps the wait loop inside the send's idle wait almost without a break.
    fix: "In watchDeadline, stop setting watch.lastTry = now before run.sendWithin. Set watch.lastTry = run.clock.Now() after sendWithin returns, on both the error and the success path, so deadlineLineRetry spaces the end of one attempt from the start of the next. Keep the spacing check before the send as it is."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/deadline_test.go#TestWait_DeadlineNotice
    summary: No row has a deadline line the session does not take, so the retry on a later tick and the deadlineLineRetry spacing are both untested.
    fix: "Add a TestWait_DeadlineNotice row whose first send of the line does not land, for example a fakeReed CaptureQueue that does not show the line on the first attempt and shows it later. Assert that exactly two lines are typed, that the second comes no sooner than 30s of run clock after the first attempt, and that the parent still gets one notice. The row must fail when the lastTry spacing check is removed or when typed is set on a failed send."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/deadline_test.go#TestWait_DeadlineNotice
    summary: No row covers the pause deferral, which the change description claims, so dropping the run.covered check in watchDeadline passes every test.
    fix: "Add a TestWait_DeadlineNotice row in which a pause record covers the run's strand while the deadline is within the lead, then lifts. Assert that no notice and no line goes out while the run is covered, and that both go out after it lifts, naming the time left against the moved deadline. Reuse the pause-record fixture the shuttleengine package's existing pause tests use; it was not read for this review, so the fixer locates it."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/deadline.go#watchDeadline
    summary: The time left that the typed line names is computed before sendWithin, whose idle wait can last up to shuttle.send_ready_timeout_s, so the line can overstate the time left by up to a minute.
    fix: "In watchDeadline, word the typed line so a delayed delivery does not make it false. Either have deadlineSessionLine name the deadline as a clock time read from run.deadline instead of a duration, or prefix the duration with \"about\" and round left down to the minute. Update the prefix assertion in TestWait_DeadlineNotice to match."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/deadline.go#watchDeadline
    summary: Once the line has landed, a pause or machine sleep that moves run.deadline out leaves both warnings naming the old time left, and nothing warns again when the moved deadline comes within the lead.
    fix: "Add a warnedFor time.Time field to deadlineWatch, set to run.deadline when the line lands. At the top of watchDeadline, when watch.typed is true and run.deadline is past warnedFor by more than the lead, reset the watch to deadlineWatch{} so both warnings go out again against the moved deadline. Add a TestWait_DeadlineNotice row for it."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:684
    summary: The overview's list of the notices an autonomous run sends its parent leaves out the new deadline notice and the line typed into the session.
    fix: "In docs/overview.md, after the line reading \"and once per edit loop, ...\" at L686, add a clause saying that a run whose spec sets a deadline notice notifies its parent once when the run deadline is that lead away, and types one line into its session asking it to commit and write down its state."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/deadline_test.go#TestWait_DeadlineNotice
    summary: The empty-LimitKey branch of deadlineParentNotice, which leaves out the raise sentence, has no row.
    fix: "Add a TestWait_DeadlineNotice row with LimitKey empty, and add a wantRaise bool field to the table. Assert that the notice holds \"raise \" only when wantRaise is true. Set wantRaise true on the existing rows that get a notice."
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/deadline_test.go#TestWait_DeadlineNotice
    summary: No row has a notifier that returns an error, so nothing pins that the line is still typed and the outcome unchanged when the parent's notice fails.
    fix: "Add a TestWait_DeadlineNotice row whose notifier returns an error, with a notifierErr bool field in the table. Assert one notice attempt, one typed line and OutcomeTimeout."
---

### [MEDIUM] The deadline line's retry spacing runs from the start of an attempt

**Location:** `internal/shuttleengine/deadline.go#watchDeadline`

**Issue:** `watchDeadline` sets `watch.lastTry = now` before it calls `run.sendWithin`.
`sendWithin` reaches `awaitIdleSession` (`send.go:212-235`), which waits up to `shuttle.send_ready_timeout_s` (60 by the template) on a session whose turn is running before it fails with `ErrSessionBusy`.
On the next tick, `now - lastTry` is already about 60s, which is past `deadlineLineRetry`, so the next attempt starts at once.
Take a writer busy in one long turn through the whole lead.
The loop then spends about 60s of every 61s inside the idle wait.
Event polling, the gate rechecks, `watchDialog`, `watchEditLoops` and the liveness check are held off for most of the lead.
The constant's own comment (`deadline.go:15-16`) says the spacing exists to prevent exactly that.
A session that has ended its turn and waits on background shells reads ready (`readiness.go` `judgeReadiness`, `SessionBusy` with no running turn), so the issue's own case lands on the first attempt.
The defect hits a session that stays inside a turn.

### [MEDIUM] Retry and spacing of the deadline line are untested

**Location:** `internal/shuttleengine/deadline_test.go#TestWait_DeadlineNotice`

**Issue:** In every row the first send of the line lands, because the fake reed's last capture entry sticks.
No row reaches the `sendWithin` error branch, the retry on a later tick or the `deadlineLineRetry` check.
Removing the spacing check, or setting `typed` on a failed send, passes every row.
This is the behaviour F1 is about, so the row that F1's fix needs is the row this finding asks for.

### [MEDIUM] The pause deferral is untested

**Location:** `internal/shuttleengine/deadline_test.go#TestWait_DeadlineNotice`

**Issue:** `watchDeadline` returns while `run.covered` is true, and the change description and the first commit message both claim "A pause defers both".
No row sets a pause record, so no row would fail if the check were dropped.

### [LOW] The typed line's time left can be stale

**Location:** `internal/shuttleengine/deadline.go#watchDeadline`

**Issue:** `left` is rounded once, then passed into `deadlineSessionLine` before `sendWithin`.
The idle wait inside `sendWithin` is capped only at the run deadline (`send.go:212-215`).
A line built with 1m0s left can land with almost nothing left and still say "stopped in 1m0s".

### [LOW] A warning given before a pause is not given again

**Location:** `internal/shuttleengine/deadline.go#watchDeadline`

**Issue:** `observePause` moves `run.deadline` out by each pause and detected sleep (`wait.go:502`).
Once `watch.typed` is true, `watchDeadline` returns at once.
Take a warning with 10m left, then a 1h pause: the session and the parent were told 10m, and the stop comes about 1h10m later with no second warning.
That is the focus directive's question on deadline movement after the warning.
Before the line lands, the code reads the moved deadline correctly.

### [LOW] The overview's notice list leaves out the deadline notice

**Location:** `docs/overview.md:684`

**Issue:** The shuttle section of `docs/overview.md` lists each notice an autonomous run sends its parent: one per held turn end, one per dialog past 60 s and one per edit loop.
The deadline notice and its typed line are new behaviour of the same kind, and the list does not name them.
`internal/shuttleengine/doc.go` does.

### [LOW] The empty-LimitKey notice has no row

**Location:** `internal/shuttleengine/deadline_test.go#TestWait_DeadlineNotice`

**Issue:** `DeadlineNotice.LimitKey`'s doc says "Empty names no key", and `deadlineParentNotice` has a branch for it.
Every row passes `step.timeout_min`, so that branch is never run.

### [NIT] A failing notifier has no row

**Location:** `internal/shuttleengine/deadline_test.go#TestWait_DeadlineNotice`

**Issue:** `watchDeadline` logs a notifier error and goes on to type the line.
No row has a notifier that fails, so that path is not pinned.

## Handler notes

These are the focus questions the round settled with no finding:

- **Session states.**
  A session in a running turn, waiting on a question, holding a draft or showing a dialog makes `sendWithin` fail busy.
  The line is retried, which F1 bears on.
  A turn end held on background shells reads ready, so the issue's case gets the line and a turn.
  A gated run idle at its boundary while a gate entry is pending takes the line as a new turn.
  `boundaryIdle` then clears the boundary, and the gate is evaluated again at that turn's end, as it is for the other lines shuttle types.
- **Reattach.**
  `Wait` runs once per `Run`, through `RunGated` or `attachAndWait`, and `attach` builds a fresh deadline (`attach.go:342`).
  The per-`Wait` reset therefore repeats no parent notice within one deadline.
- **A raised limit on resume.**
  `wireDarn` loads `darn` config in each `lym loom` process, so a resumed `Darn-Write` reads a raised `darn.writer_timeout_min`.
  The parent notice's advice holds.
- **Other sessions.**
  The cold gate fixer runs under its own timeout (`gatefixer/rowgate.go` `Timeout`), not `darn.writer_timeout_min`.
  Seat advisors do not carry the notice.
  The chair is the one session this limit stops.
- **The config key.**
  A layer stack without the key loads the template default.
  An older binary reading a file that sets the key only logs an unknown-key warning (`configengine/config.go` `warnUnknownKeys`).
  The `two-way` door and the `shuttle` blast radius stand.
  `CategoryNone` is right under `PATTERN-config-layers`, since the key only adds a notice.
  The refusal message and `LimitKey` name keys through `keyName` from named constants.
- **Doc paragraphs.**
  The new sentences in `shuttleengine/doc.go` and `darnengine/doc.go` agree with their neighbours.
  "A notice is never typed into a pane" stays true, since the typed line is not the parent's notice.

## Rejected

- code-tests finding 4, that the per-`Wait` reset of `deadlineWatch` is untested: `Wait` runs once per `Run` and an attach builds a new `Run`, whose watch starts at the zero value anyway. The reset has no behaviour a test could tell apart.
