```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions in the board entry and the added entry (lens code-scope).

**Changes, and the decision each traces to**

| Change | Traces to |
|---|---|
| C1. `rate.go` `Measurement`, `StorePeak`, `measurementsPath`; `cli.go` `check` stores the peak; `check` help | G1, only in part (F1) |
| C2. `Block.Bytes` in `divide.go` | forced by G1 (file bytes) |
| C3. `MeasuredRate`, `ReadMeasurements`, `cli.go` `measuredRate` | G2, G3, G4 |
| C4. `DefaultRate` moved to `rate.go` and returned when no block counts | G4 |
| C5. `division` struct, `rate` and `rate_from` in the output, `divide` help | G5 |
| C6. `--rate` defaults to 0, validation `rate < 0` | G6 |
| C7. Measurements in their own file, keyed by plan time and block name | G7, and the replace rule of G1 |
| C8. Spec: `--rate` step dropped, pilot block near the full target, check every pilot block before dividing again | G8; the last is forced by G7, since `check` reads the current plan |
| C9. Both `edit-directive.md` copies, and the spec's "Run each lead in the background" | A1 |
| C10. Spec: number of leads settled in step 1, 6 by default | A2 |
| C11. Spec: a lead's skill check, skills named in the lead's prompt, coordinator's handling of a missing skill | A3; the last two are forced by it |
| C12. Spec: one lead on one area first | A4 |
| C13. `rate_test.go` | G9 |
| C14. `rewrite_integration_test.go`: peak 60,000 and two more divides | forced by C1, C3 and C6 |
| C15. `docs/overview.md`, `doc.go`, `lymdirs/dirs.go` comment, `PATTERN-lym-files.md` | forced by C1 and C3 |

No change traces to none.

**Decisions, and the changes that build each**

- G1, `check` stores a finished block's peak; zero stores nothing; a new check replaces: C1, C2, C7. Built in part, see F1.
- G2, rate from the same round and model with effort, leaning high: C3.
- G3, a small block does not set the rate: C3.
- G4, `DefaultRate` with no usable measurement: C3, C4.
- G5, `divide` prints the rate and its origin: C5.
- G6, `--rate` only as an override: C6.
- G7, measurements survive a new plan: C7.
- G8, the coordinator spec's rate step and pilot size: C8.
- G9, table test over the pure rule: C13. It has rows for none, one, several, a small block, and another round, model or effort.
- A1, background leads and the shell rule agree: C9. The exception is worded for any instructed command, not the coordinator alone. I raise no finding: the directive is one text shared by all roles, and the ban stays for commands no instruction asks for.
- A2, how many leads run at once: C10.
- A3, a lead checks its skills: C11.
- A4, one lead on one area first: C12.

**Findings**

F1
- Severity: MEDIUM
- Class: scope
- Location: `internal/rewritecli/cli.go:335`
- Summary: `check` stores a peak only for a block that passes, while the board entry has it store the peak of a finished block and exempts only one whose peak reads zero.
- Evidence:
  - The guard in `check` is `if err != nil || len(verdict.Reasons) > 0 || verdict.PeakContext == 0`.
  - The entry says: "`check` stores the measured peak of a finished block" and "checking a block again replaces its measurement". No `Added after Discussion` entry narrows either.
  - Because of the guard, a block that passed once and fails a later check keeps its old measurement, so that check replaces nothing.
  - `_lym/landing/summary.md` states the narrowing under `## Design decisions` ("Only a block that passes its check is measured"), but not as a departure from what was asked.

**Tool calls:** none. No throwaway repository was created.
