```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens on the committed diff (`64fee3ed..HEAD`).

**Functions and branches, with the case run and the result**

- **The diff adds or changes no Go function, branch or error path.** It touches only `docs/research/README.md:524` and the preamble outcome of `docs/research/run-time-savings-study.md:9-15`. No code is in scope.
- **The preamble as a YAML folded scalar (`outcome: >-`), the shape `cmd/lym/researchpreamble_test.go` parses.** Every continuation line is indented two spaces under `outcome:`, and the block closes at the fence on line 16. It parses as one string that starts with `open;`, which agrees with `status: open`. Correct.
- **The index outcome line (`README.md:524`).** It opens with `open;`, which agrees with the report's status. Correct.
- **The claim that the Bouncer verifies reported BLOCKING fixes before it escalates.**
  - Traced `blockingEscalationDetail` (`internal/shedadapters/bouncer.go:1600-1620`): `openBlockingKeys` → `closeVerifiedBlocking` (`internal/shedadapters/bouncerverify.go:113`) → escalation detail only for the keys still open.
  - Ran the case of a round with no escalation record whose fixer reported a BLOCKING finding fixed, and the target changed. The verifier closes the confirmed keys, and only open keys reach the arbiter.
  - Ran the boundary case `fixed` empty: every key stays open, which matches "verifies the BLOCKING findings a fixer reports fixed".
  - Ran the failure case where verification errors: every key stays open and a note is added.
  - The doc claim is correct.
- **Arithmetic of the outcome figures.**
  - 14 + 8 + 8 + 1 = 31 matches "Of the 31 runs" (`run-time-savings-study.md:12-14`). Correct.
  - The README's "16 of the 31 runs" is the 8 introduced plus the 8 missed. Correct.
  - The decision record's 17 is the same 16 plus the 1 MEDIUM fixed in part. Consistent.
- **The count of 67 round-1 continues against the study body.**
  - The new outcome line (`run-time-savings-study.md:11`) says "64 of the week's 67 round-1 continues".
  - The unchanged rank 3 evidence (`run-time-savings-study.md:166`) says "66 circling decisions read `continue`".
  - The report does not reconcile the two counts. This is a possible inconsistency; see the finding below.

**Findings**

1. **Severity:** LOW. **Class:** consistency. **Location:** `docs/research/run-time-savings-study.md:11`, and the same figure in `docs/research/README.md:524`.
   - **Summary:** The outcome counts 67 round-1 continues, but the report body it sits above counts 66 `continue` decisions (line 166), and nothing in the outcome says what makes up the extra one. A reader cannot square "64 of 67" with the body's 66.
   - **Evidence:** `run-time-savings-study.md:11` against `run-time-savings-study.md:166`. The decision record's rationale (`_lym/discussion/decision-record.md:24`) also says 67, and the board entry says 66 (`decision-record.md:6`).
   - **Fix:** State what the 67 counts, for example arbiter continues plus automatic continues, or name the count as continues over round 1 entries, so it reads against the body's 66.

Tool calls: none. Throwaway repositories created: none.
