---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/beamcli/dobbyintake_integration_test.go:158
    summary: "TestHubIntakeDeps_ReadsTheBoard still hand-writes the hubissues.IssueRead values it feeds unrecordedIssues (lines 158-163): issue numbers that production gets from GitHub and trust verdicts hubissues computes. PATTERN-test-stand-ins forbids a change to add a stand-in for a repository module's output, and a stand-in for GitHub must sit below hubissues and answer only recordings. The beamcli table of docs/research/no-fake-other-modules/loom-landing.md does not list the new stand-in either."
    fix: "Two choices; the record's GitHub half decides which can be built now. Choice A, build what is missing: add a ghrec recording of an open-issue read made through hubissues against a real repository, with issues an import or fold records and issues it does not, an outsider among them. Then in dobbyintake_integration_test.go replace the hand-written reads block (lines 158-163) with reads from hubissues.New(<the replay's client>, owner, name).ReadOpenIssues(), and assert unrecordedIssues over them. hubissues.New takes a *github.Client (internal/hubissues/hubissues.go:85), and ghrec's Replay exposes a go-github Client (internal/testkit/ghrec/ghrec.go package doc). Unverified: whether ghrec's scenario harness (scenarios_test.go, recordings_realgithub_test.go, not read) can record a hubissues scenario rather than a pullrequest one. Making the recording needs a real-GitHub run with a token, which the record leaves to the GitHub half. Choice B, accept the gap until then: delete the reads block and the unrecordedIssues call and assertion (lines 158-171), fold unrecordedIssues back into unrecordedOpenIssues in internal/beamcli/dobbyintake.go, and leave the filter untested. In the List closure row of docs/research/no-fake-other-modules/mail-board.md, drop the clause saying the board filter is already driven in dobbyintake_integration_test.go."
  - id: F2
    carries: F2
    severity: MEDIUM
    class: scope
    location: internal/dobbyengine/intake_test.go:81
    summary: "The record asks to move the dobbyengine intake seam tests onto the real beamcli wiring for every seam that is not GitHub. The diff moves none: intakeHarness.daemonOver still fills Level, Notes, EntriesCreated and Post with closures. The reason the change description and the new row of docs/research/no-fake-other-modules/mail-board.md:132 give is false. They say the cases reach beamcli only through a new exported tick entry, but dobbyengine.Run (internal/dobbyengine/loop.go:272) is exported. It runs the intake step on every tick through Deps.Intake (loop.go:872), and beamcli calls it in production (internal/beamcli/cli.go:792)."
    fix: "Two choices. Choice A, build the move: in internal/beamcli, add a tier1 test over a hubforge hub that runs dobbyengine.Run with Intake from hubIntakeDeps and drives the intake cases of TestIntakeStep_UnderFull, TestIntakeStep_HoldsWhatFullCannotVouchFor and TestIntakeStep_BelowFullConcludesOnly. Keep only the GitHub List read and the LLM shuttle as stand-ins below their modules. Then delete the matching Level, Notes, EntriesCreated and Post closures from intakeHarness in internal/dobbyengine/intake_test.go. Unverified: whether Run's lock, probe, owner reads and other Deps can be filled in a beamcli test within the package's time budget, and whether a recorded session stand-in exists for the intake agent's shuttle. Run's body past loop.go:300 and the kits under internal/testkit were not read for this. Choice B, accept the gap: keep the closures. Reword the first new row of docs/research/no-fake-other-modules/mail-board.md (line 132) and the second Design decisions bullet of _lym/landing/summary.md to name dobbyengine.Run as the existing exported route the cases can move through, in place of the claim that a new exported tick entry is needed."
prior:
  - id: F1
    status: open
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: "Line 137-138 now reads that the creation time is checked against EntriesCreated and the handle goes unchecked, which matches the assertions at lines 152-156."
  - id: F4
    status: resolved
    answer: "The List closure row now reads real and names beamcli's board filter beside hubissues. internal/testkit/ghrec exists and holds only the pull-request-edit recording, which the row's own wording (scenarios that drive a pull request client today) states."
  - id: F5
    status: resolved
    answer: "The dobbyintake.go bullet now says the board is loaded after the GitHub read, that a record written or dropped during that read counts, and that the GitHub error is returned when both would fail. internal/beamcli/dobbyintake.go bears out all three: ReadOpenIssues runs first and returns early on error, and unrecordedIssues loads the store afterwards."
---

### [BLOCKING] The filter test hand-writes hubissues' output

**Location:** `internal/beamcli/dobbyintake_integration_test.go:158`

**Issue:** The test builds `[]hubissues.IssueRead` by hand: four issue numbers, two of them marked `Untrusted`.
In production those values come from `hubissues.Repo.ReadOpenIssues`, which reads the numbers from GitHub and computes each `Untrusted` verdict itself (`untrusted`, `internal/hubissues/hubissues.go:217`).
`unrecordedIssues` interprets the numbers by looking them up against the board's recorded issues, so the exemption for a value the code only passes on does not cover them.
`PATTERN-test-stand-ins` forbids hand-written output of another repository module and requires a GitHub stand-in to sit below `hubissues` and answer only recordings.
Its Standing fakes section says no change adds a stand-in the rule forbids.
The record's Added after Discussion entry asks for this filter to be tested now, and the constraint wins where the two conflict.
The new stand-in is also missing from the `beamcli` table of `docs/research/no-fake-other-modules/loom-landing.md`.
The parent ruled the finding in scope, so it is carried as `design`.
The fix's two choices say what each route needs: one is buildable today and drops the filter's coverage, and the other needs a GitHub recording made against real GitHub.

### [MEDIUM] The dobbyengine intake seam tests were not moved, for a reason the code disproves

**Location:** `internal/dobbyengine/intake_test.go:81`

**Issue:** The record asks to move the dobbyengine intake seam tests onto the real `beamcli` wiring wherever the seam is not GitHub.
`intakeHarness.daemonOver` still feeds `Level`, `Notes`, `EntriesCreated` and `Post` from hand-written closures, and no test in the diff replaces any of them.
The change description gives the reason that the tests drive the unexported intake step and that moving them would need an exported tick entry only tests call.
The first new `mail-board.md` row gives the same reason.
`dobbyengine.Run` is exported, runs the intake step on its ticks through `Deps.Intake`, and is what `lym beam dobby` calls, so a `beamcli` test can reach the step without a new entry point.
The new `beamcli` test pins how the real wiring turns a board into `NoteView` values, but the triage rules in `dobbyengine` still run only over closures.
The parent ruled the finding in scope, so it is carried as `scope`.

## Rejected

- Focus 5, the `dobbyintake.go` bullet of `_lym/landing/summary.md`: its claims hold against `internal/beamcli/dobbyintake.go` (see the F5 prior answer).
- Focus 3, the rows for the `intakeHarness` closures: each row names the modules its closure stands in for, `beamcli` over `hubgeom`, `boardengine` and `orchcli`, and for `List` the board filter beside `hubissues`.
  The false reason in the first row is part of F2.
- Focus 4, the comments around the `cmpopts.IgnoreFields` comparison: they match the assertions below them (F3 resolved).
- `TestHubIntakeDeps_ReadsTheBoard` passes on this tree through `lym gate test --tier 1 ./internal/beamcli`.
