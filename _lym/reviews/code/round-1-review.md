---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/stopclass/stopclass_test.go#TestSettle_TableRows
    summary: No test pins the Level and Verdict string values the Exports fix, so changing LevelOn to another string passes the suite and breaks the stopclass.Level(level) conversion from dobbyengine.AutonomyLevel
    fix: "In internal/stopclass/stopclass_test.go (package stopclass_test), add one tier0 table-driven test, TestLevelAndVerdict_HoldTheirRecordedStrings, opening with tiergate.Require(t, 0) and t.Parallel(). Its rows compare each constant's string with a literal: string(stopclass.LevelOff) == \"false\", string(stopclass.LevelOn) == \"true\", string(stopclass.LevelUnattended) == \"unattended\", string(stopclass.VerdictLym) == \"lym\", string(stopclass.VerdictOrch) == \"orch\", string(stopclass.VerdictOperator) == \"operator\". Use literals, not beamsetting's constants, so the test file adds no import."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/stopclass/stopclass_test.go#TestSettle_TableRows
    summary: TestSettle_TableRows walks a hand-written class list, so a class later added to table but not to the test gets no verdict check and the acceptance criterion's every class stops holding unseen
    fix: "Add internal/stopclass/export_test.go in package stopclass with func TableClasses() []Class returning the keys of table. In TestSettle_TableRows, after the loop, build the set of tt.class over tests and t.Errorf for each class TableClasses() returns that the set lacks, and for each set member TableClasses() lacks, naming the class."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-leaf-packages.md:178
    summary: The entry says in the present tense that the driver, the dobby and tests read the table, though nothing outside the package calls Settle at HEAD, and it lists the readers by name
    fix: "Replace lines 178-179 of pattern/PATTERN-leaf-packages.md with the one line: It holds the stop classes and the one settlement table that decides who settles each; no other package decides who settles a stop class."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/stopclass/doc.go:19
    summary: The package doc states other packages' behaviour, the orch's relay and the orch's or dobby's judgment, and enumerates the other settlers, against PATTERN-code-conventions' rule that doc.go documents only its package
    fix: "In internal/stopclass/doc.go: delete line 19 (The orch relays to the operator every halt it does not settle.); delete line 27 (Such settlers are the review arbiter, the stop tackler, a hand-over to a newer build and the respawn caps.); and replace line 32 with: Settle answers the counted cases alone, and its caller judges the rest."
---

The diff adds `internal/stopclass` and its `PATTERN-leaf-packages` entry, and builds the board entry's Goal: one constant per D2 row, `Level`, `Verdict`, `Settle` and `Decision` with the exported signature, and lym's bound per class.
I checked the table cell by cell against D2 and found no mismatch.
Rows whose lym column holds a count (board claim, agent failure, bounce budget, gate attempts) have bound 1.
The two waits are unlimited.
Every third-halt and always operator case matches D2's operator column, and at `false` no class reaches `operator`.
No mechanical gate's subject is raised here, and no finding is BLOCKING.

### [MEDIUM] Level and Verdict strings are unpinned

**Location:** `internal/stopclass/stopclass_test.go#TestSettle_TableRows`
**Issue:** The Exports fix `Level`'s values as the strings `dobbyengine.AutonomyLevel` holds (`internal/dobbyengine/config.go:45-50`, `internal/beamsetting/beamsetting.go:60-65`), so that a consumer converts with `stopclass.Level(level)`.
Every test compares constant with constant, so a changed string passes the suite, and the first consumer's conversion then panics in `Settle`'s default branch (`stopclass.go:210-211`).
`Verdict`'s values are documented as the stamp a halt records, and they have the same gap.

### [LOW] The table test does not follow table's class set

**Location:** `internal/stopclass/stopclass_test.go#TestSettle_TableRows`
**Issue:** The rows at `stopclass_test.go:288-303` cover all sixteen classes in `table` today (`stopclass.go:174-191`).
Nothing ties the two lists together, so the acceptance criterion's "every class" holds only while both are edited together.

### [LOW] PATTERN entry names readers that do not exist yet

**Location:** `pattern/PATTERN-leaf-packages.md:178`
**Issue:** "so the driver, the dobby and tests read one answer" is present tense, but a search outside the package finds no caller of `Settle`.
It also lists the readers by name, so the list goes stale when the readers change.
The rule itself, that no other package decides who settles a stop class, stands alone.

### [LOW] Package doc describes other packages

**Location:** `internal/stopclass/doc.go:19`
**Issue:** Line 19 describes what the orch does, and line 32 assigns judgment to the orch or the dobby.
Line 27 lists the other settlers by name; the change description's list also includes the landing's own handling, so the two lists already differ.
`PATTERN-code-conventions` says a package's `doc.go` documents only that package.

## Focus verdicts

- Bound 0 on rows whose lym column names a settle (stale build, the two escalations, landing, unnamed): not a defect.
  D2's lym cell for each of these names another settler: the arbiter, the tackler, a hand-over, or "as today".
  The Goal leaves the driver rows that take their bounds to `driver-settles-stops`.
  A count bound in this table would add a second settler beside one that already runs.
  The dead-driver caps are ones the row "records and does not change", and they stay with the dobby and batten.
- `Settle`'s order and comparison: correct on every path.
  `Decision.Bound` is set before the switch and is right on each return.
  `lymSettles < bound` means fewer settles than the bound, and `BoundUnlimited` short-circuits before the comparison.
- Dead driver and run question: `Settle` cannot reach their uncounted operator cases.
  The exported signature carries no input for those facts, D2 has the orch classify the *(orch)* rows, and the doc says so.
  Not a defect.
- `Level` constants match `beamsetting`'s strings.
  `LookupAutonomy` reads a refused value as `AutonomyOff` and never yields another string, so the panic on an unknown level can only come from a caller's bug.
  No PATTERN rule forbids it: `PATTERN-refusal-way-forward` governs webster, shed and loom refusals, not a leaf's programmer-error panic.
- Change description: its claims hold.
  The `two-way` door is right, since the diff adds a package with no caller and changes no record, config meaning or outward push, and the `stopclass` blast radius covers what the diff can break.

## Rejected

- code-tests finding 3 (redundant `PastLymBoundGoesToOrch` and `WaitIgnoresHaltCount` rows): `PastLymBoundGoesToOrch` passes halts 1 with settles 1, a pair the grid never passes, since the grid always sets settles to halts minus one. So it is the only row that fails if the bound is compared against the halt count instead of lym's settles. `WaitIgnoresHaltCount` passes halt counts beyond the grid's three. Neither row duplicates the grid.
- The `Class` and `Verdict` comments calling their values the stamp a halt records: these state the values' purpose as a contract for the consumers the Goal names. They are not a claim about current readers.
