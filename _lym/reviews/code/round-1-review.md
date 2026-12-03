---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: internal/beamcli/dobbyintake_integration_test.go:157
    summary: The new test hand-writes hubissues.IssueRead values, hubissues' output and trust verdict, a stand-in PATTERN-test-stand-ins forbids a change to add, while the record asks for the unrecordedOpenIssues filter to be tested before any GitHub stand-in exists.
    fix: "Ask the run's parent to rule, since the constraint and the record's Added after Discussion entry conflict and no compliant test is buildable today. Choice A, accept the gap: the parent records an added entry that admits the hand-written hubissues.IssueRead reads in TestHubIntakeDeps_ReadsTheBoard until the GitHub half lands; the fixer then adds a row for them to the beamcli table of docs/research/no-fake-other-modules/loom-landing.md (Stand-in: hand-written hubissues.IssueRead reads; Test files: dobbyintake_integration_test.go; Simulates: open issues with trust verdicts, hubissues over GitHub; Verdict: external; What replaces it: hubissues' real reader over the recorded GitHub stand-in the real-GitHub test adds). Choice B, build what is missing: drop the reads block at dobbyintake_integration_test.go:157-170 and the unrecordedIssues split, and test the filter through unrecordedOpenIssues once a recorded GitHub stand-in exists under internal/testkit; no such kit exists today (trustServer is hand-written and private to hubissues_test.go), so B waits for the GitHub half."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/intake_test.go:81
    summary: The record asks to move the dobbyengine intake seam tests onto the real beamcli wiring for every non-GitHub seam; the diff moves none, and the change description's reason that this needs a test-only exported tick entry overlooks the exported dobbyengine.Run, which runs the intake step in production.
    fix: "Ask the run's parent to rule. Choice A, accept the gap: the parent records an added entry that keeps intakeHarness's Level, Notes and EntriesCreated closures, with the beamcli test pinning the board side of the contract; the fixer then rewords the first new row of docs/research/no-fake-other-modules/mail-board.md so it names dobbyengine.Run as the exported route rather than saying a new tick entry is needed. Choice B, build the move: in internal/beamcli, drive the intake cases of TestIntakeStep_UnderFull and its siblings through dobbyengine.Run over hubIntakeDeps on a hubforge hub at tier1, and delete the matching closures from intakeHarness. Unverified: whether Run's lock, probe and other Deps can be filled in a beamcli test at a cost the package's time budget holds; Run's body past loop.go:300 was not read."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/beamcli/dobbyintake_integration_test.go:137
    summary: The comment says the ignored Handle and Created are checked against EntriesCreated below, but EntriesCreated maps slug to time only and nothing checks Handle.
    fix: "Reword the comment at dobbyintake_integration_test.go:137 to claim only Created, for example: // The creation time is the board's own, checked against EntriesCreated below; the handle is the board's own and goes unchecked."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/no-fake-other-modules/mail-board.md:133
    summary: The intakeHarness List closure row reads external, but the closure stands in for beamcli's recorded-issue filter over boardengine as well as for GitHub, and the index defines external for something outside the repository alone.
    fix: "In the List closure row of mail-board.md, set the Verdict to real and make What replaces it read: beamcli's List wiring, its board filter over a real board and hubissues over the recorded GitHub stand-in the real-GitHub test adds; the board filter is already driven in beamcli's dobbyintake_integration_test.go."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description says unrecordedOpenIssues returns what it returned before, but loading the board after the GitHub read now leaves out an issue recorded while the read runs, which the old order listed."
    fix: "In the dobbyintake.go bullet of _lym/landing/summary.md, replace \"what it returns is unchanged\" with: an issue the board records while the GitHub read runs is now left out of the listing, which the old order listed; otherwise it returns what it did."
---

### [BLOCKING] The filter test hand-writes hubissues' output

**Location:** `internal/beamcli/dobbyintake_integration_test.go:157`

**Issue:** `unrecordedIssues` takes `[]hubissues.IssueRead`, and the test builds those reads by hand, `Untrusted` verdicts included.
`hubissues` is a module of this repository, and the trust verdict is its own output.
`PATTERN-test-stand-ins` says a test never hand-writes another module's output and that no change adds a stand-in the rule forbids;
a stand-in for GitHub must sit below `hubissues` and answer recordings, never hand-written values.
The change description says so itself: the reads "stand for what GitHub answers".
The record's added entry asks for the `unrecordedOpenIssues` filter to be tested now, while the GitHub stand-in waits for its own task.
The constraint wins over the prompt, so this is BLOCKING, but only the parent can settle the conflict:
no compliant way to feed the filter exists in the repository today.
The affected-set lens's finding that the inventory lacks a row for this stand-in is folded in here, as choice A's doc edit.

### [MEDIUM] The dobbyengine intake tests stay on hand-written closures

**Location:** `internal/dobbyengine/intake_test.go:81`

**Issue:** The added entry asks to move the dobbyengine intake seam tests onto the real beamcli wiring wherever the seam is not GitHub.
`intake_test.go` is unchanged: `Level`, `Notes` and `EntriesCreated` stay closures that simulate `beamcli`.
The change description gives the reason that the intake step is unexported, `beamcli` imports `dobbyengine`, and a move would need an exported tick entry that only tests call.
`dobbyengine.Run` (`loop.go:272`) is exported, production calls it, and it runs `intakeStep` through `Deps.Intake` (`loop.go:873`), so the stated reason is incomplete.
Driving the whole daemon from `beamcli` may still be too costly, which is the parent's call.
`Post` staying a closure fits the record, since it reaches a live session.

### [LOW] The Handle comment overstates what the test checks

**Location:** `internal/beamcli/dobbyintake_integration_test.go:137`

**Issue:** `cmpopts.IgnoreFields` drops `Handle` and `Created`, and the comment says both are checked against `EntriesCreated`.
`EntriesCreated` returns `map[string]time.Time`, and the loop at lines 151-155 compares only `Created`.

### [LOW] The List row's verdict misses the beamcli half

**Location:** `docs/research/no-fake-other-modules/mail-board.md:133`

**Issue:** The `List` closure simulates `beamcli`'s board filter over `boardengine` and `hubissues` over GitHub.
The row's verdict `external` names only the GitHub half, while its own replacement text drives the board half in `beamcli`.

### [LOW] The change description says the listing is unchanged

**Location:** `_lym/landing/summary.md`

**Issue:** The reorder in `unrecordedOpenIssues` loads the board after the GitHub read.
An issue imported or folded while the read runs is now left out, where the old order listed it again.
The change is an improvement, and the correctness lens found no failure path it breaks, but the description's "what it returns is unchanged" does not hold for that case.

## Rejected

- The correctness lens's cases: no finding to reject; every changed path returns the right result and error.
- The tests lens noted the hand-written reads as out of its lens; that is F1.
- The scope lens raised the unmoved dobbyengine tests as class `scope`; kept as F2 under class `decision`, since whether driving `dobbyengine.Run` from `beamcli` is affordable is unverified and the choice is the parent's.
- The affected-set lens's MEDIUM on the missing `beamcli` inventory row is merged into F1: the row is owed only if the parent admits the stand-in.

Merge danger: the `two-way` door holds; the production change reorders two reads and changes no record, config meaning or outward push, and `dobby` covers what it can break.
The new test passed at tier1 through `lym gate test --tier 1 ./internal/beamcli -- -run TestHubIntakeDeps_ReadsTheBoard`.
