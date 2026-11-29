---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/testkit/ghrec/recordings_test.go:392
    summary: The TransportFailure row of TestReplay_FailsWithTheTextTheClientReadWhenRecorded repeats coverage TestRecorderAndReplay_BindTheTestsOwnValues already held at the review base
    fix: "In internal/testkit/ghrec/recordings_test.go, delete the TransportFailure row (the table entry opening at line 392) from TestReplay_FailsWithTheTextTheClientReadWhenRecorded and keep the FailedBodyRead row. TestRecorderAndReplay_BindTheTestsOwnValues already pins the same transport failure at lines 165, 190, 222 and 298, and pins a reading's error text being placeheld and bound through its editFailure reading. In _lym/landing/summary.md line 24, change \"a transport failure and a failed read of an answer body are recorded as the bare cause\" to \"a failed read of an answer body is recorded as the bare cause\", so the description matches the test."
---

### [LOW] The transport-failure row duplicates an existing test

**Location:** `internal/testkit/ghrec/recordings_test.go:392`

**Issue:** The new table test's `TransportFailure` row makes the recorder's transport fail with `connection reset by recorded peer` and checks three things: the client's wrapped text, the recorded bare `Err` with a placeholder path, and the replayed text under `http://ghrec.invalid/`.
`TestRecorderAndReplay_BindTheTestsOwnValues` already did all three at the review base (`recordings_test.go:165`, `:190`, `:222`, `:298`), with the same cause text.
The row's check on a reading's error text is covered there too, through the `editFailure` reading.
The board entry listed the transport failure text as a hand-check gap, but the base suite already covered it.
Only the `FailedBodyRead` row adds coverage.
PATTERN-test-speed requires a test to pin behaviour no other test covers, so the row is redundant.

## Rejected

- The mail test never checks `Remaining`, so a row that skipped the edit would pass. Not a defect: the test's name and doc comment are about mail, and landingshed's own tests pin the entry edit (`prreview_test.go:322,328`, `prreview_wait_test.go:1040`). Sending other text, or sending the edit twice, still fails through the `Unanswered` cleanup.
- The recording's rate-limit headers switch window partway through: the reads show Used 81–86, and from the PATCH on Used 3–6 with an earlier reset. This fits githubclient's 401 replay re-resolving the token, with the recorder dropping the retried 401. It is no sign of a spliced or hand-edited file.
- The PATCH body depends on the wired `DriftVerdict` adding no section. If it did add one, the PATCH would go unanswered and the cleanup would fail the test loudly. That is not a silent defect.

## Focus verdicts

- Answer selection: on every poll of every row, the entry read gets the pre-edit status, the PATCH matches the recorded change, and every later poll gets the edited status. Sending other text or sending it twice fails the test; skipping the edit does not (see Rejected).
- `Unanswered` cleanup: it runs after `cancel` and after `Call` has returned. No goroutine that could send a request outlives `Call`. A request the row swallows as transient is still recorded as unanswered.
- Row behaviour against the base: each row still reaches its gate, mail and record assertions. The pinned-head binding keeps the entry push decision the same as under the old fake.
- Recording: it holds no credential. No literal owner or repository name remains. Literal `4` and `main`, and the bound `{base}...{head}` in `compare_url`, sit only in fields no client reads.
- New ghrec tests: each would fail if its behaviour broke, and their expected values are literals. The transport-failure row is redundant (F1).
- Docs: no stale "no recording" or "never ran" text remains. The `loom-landing.md` row agrees with the rest of that document.
- Change description: its claims hold against the diff and the recording. The door is two-way and the blast radius `testkit`, which fits a diff that touches only tests, testdata and a research doc. The one exception is the transport-failure wording that F1 fixes.
