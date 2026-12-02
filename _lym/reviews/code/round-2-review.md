---
verdict: BLOCKING
findings:
  - id: F1
    carries: F3
    severity: BLOCKING
    class: decision
    location: internal/hubissues/hubissues_test.go#trustServer
    summary: The diff still adds hand-written GitHub answers, the trustServer type and /user plus author logins in boardcli's fakeInbox, where PATTERN-test-stand-ins requires recorded answers in one GitHub stand-in; the only recording kit, internal/testkit/ghrec, records pull-request scenarios only, and no added entry of the decision record rules on the gap
    fix: "Two choices for the parent. (a) Build what is missing: extend internal/testkit/ghrec with recordings of the issue-read scenarios this diff drives (GET /user, an issue and its comments with trusted, outsider and unnamed authors, a failed login read), each recorded through a tier3 contract test against a real repository, and move TestReadIssue_JudgesEveryAuthorAgainstTheTokenLogin, TestReadOpenIssues_JudgesEachIssueApart and the boardcli strand tests (internal/boardcli/intakestrand_test.go, which drives fakeInbox) onto replays of them. (b) Accept the gap: record that this task extends the standing hand-written GitHub servers the inventory (docs/research/no-fake-other-modules/mail-board.md, the hubissues and boardcli rows) already lists for a later sweep. Unverified: that ghrec's recording format can hold issue-read scenarios; only its pull-request recordings were named in the prior round."
prior:
  - id: F1
    status: resolved
    answer: retrocli.openBoard and boardcli's PersistentPreRunE both set cfg.IntakeListing through intakeagent.IsStrand and intakeagent.BoardListing, the record path from hubgeom.IntakeRecordPath; no other board in the tree is opened with the caller's strand name, and TestRetro_FilesNothingFromTheIntakeAgentsStrand pins the retro refusal.
  - id: F2
    status: resolved
    answer: Both test files build shuttleengine.NewRunner over shuttlefake.Engine and shuttlefake.Reed and read the spec from the engine's recorded LastSpec and LastPrompt; the hand-written shuttleFake and recordShuttle are gone.
  - id: F3
    status: open
    answer: Held by the parent, and the decision record lists no added entry that settles it, so it is carried as F1.
  - id: F4
    status: resolved
    answer: The TypeLabelAddOnANote row swaps the note idea's labels to [enhancement]. With the type-label check broken the label-count check refuses it with intakeOutcomes, which lacks the row's `"kind":"note"` fragment, so the row fails.
  - id: F5
    status: resolved
    answer: The new add-clash row fails its check when the carry onto origin's entry breaks, and the harness compares Apply().Lost with a nil wantLost on every row, so dropping the outsider_text clash skip fails it too.
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
    answer: The fixer's wording keeps the orch's ban on every intake verb but start, which the prior fix text would have lifted; it is the better reading of role-intake.md's orch part.
---

### [BLOCKING] Hand-written GitHub stand-ins in the trust tests, held for the parent

**Location:** internal/hubissues/hubissues_test.go#trustServer

**Issue:** Carried from round 1's F3.
`trustServer` and the `/user` and author-login additions to boardcli's `fakeInbox` answer GitHub with hand-written responses.
`PATTERN-test-stand-ins` admits a stand-in for something outside only when it answers recordings and a contract test holds it to them.
The finding was held by the parent, and the decision record carries no added entry since, so it stays open for the parent's ruling.

## Focus answers

- Boards opened with the caller's strand name: `internal/boardcli/cli.go`'s PersistentPreRunE and `internal/retrocli/cli.go`'s `openBoard` both wire the intake listing reader for an intake strand.
  A grep of every non-test `StrandName` assignment finds no third board opener; `internal/slackcli/wiring.go` sets a pane caller's name, not a board's.
- Test stand-ins for shuttleengine and reed: both `internal/intakeagent/agent_test.go` and `internal/boardcli/intakestrand_test.go` drive a real `shuttleengine.Runner` over the shuttlefake kit's engine and reed, so no hand-written interface fake remains.
- Type-label check and the add branch's mark carry: each now has a row that fails on its break, as the `prior` answers for F4 and F5 state.

## Rejected

- `serveOptions` in `internal/boardcli/serveopen.go` clears the strand name but keeps the `IntakeListing` reader the PersistentPreRunE sets.
  A board server spawned by `lym board open` from an intake strand inherits the strand's environment, so its board would refuse every page write, since the empty strand name never matches the record.
  The intake stencil never asks the agent to open the viewer, and the effect is refused writes, not lost or wrong data.
  That puts it below BLOCKING, and an incremental round raises no new finding below BLOCKING; clearing `IntakeListing` beside `StrandName` there would close it.
