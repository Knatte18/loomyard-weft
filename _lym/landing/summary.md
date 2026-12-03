# Dobby intake seams are tested over a real board

The prime's dobby takes in GitHub issues and triages bug notes through seams that `beamcli` fills: `Level`, `List`, `Notes`, `EntriesCreated` and `Post`.
No test reached the board side of that wiring, where the bug-note filter, each note's autonomy level and the recorded-issue filter live.
`dobbyengine`'s own intake tests fed those seams hand-written values instead.

## What changes

- `internal/beamcli/dobbyintake.go`: the filter that leaves already-recorded issues out of the intake listing moves out of `unrecordedOpenIssues` into `unrecordedIssues`.
  It takes the board directory and the issue reads, and keeps each read's trust verdict.
  `unrecordedOpenIssues` now reads GitHub first and loads the board after it; what it returns is unchanged.
- `internal/beamcli/dobbyintake_integration_test.go`, a new tier1 test over a `hubforge` hub, with the prime set to `beam.autonomy` full through `configengine.Set`.
  The board is written only through `boardengine`'s writers: `UpsertTask`, `SetStatus` and `ImportIssue`.
  It holds bug notes whose level comes from the prime, from the note's own `run_settings`, or from a value the key does not take.
  Beside them it holds an imported outsider issue, an issue folded into a note, a done bug note, a non-bug note and a bug task.
  - `Level` reads full.
  - `Notes` lists the open bug notes alone, each with its level, the unread mark and the outsider mark.
  - `EntriesCreated` names every entry, and each note's creation time matches the one it names.
  - `unrecordedIssues` leaves out the imported and the folded issue and keeps the rest with their verdicts.
- `docs/research/no-fake-other-modules/mail-board.md`: the `dobbyengine` table gains rows for the intake harness closures.

## Design decisions

- Tests of GitHub's own answers are out of this change.
  They need a network tier and a GitHub test repository that do not exist yet.
  `trustServer` in `internal/hubissues/hubissues_test.go` and `fakeInbox` in `internal/boardcli/intake_test.go` stay as they are.
  So the filter test hands `unrecordedIssues` `hubissues.IssueRead` values, which stand for what GitHub answers.
- `dobbyengine`'s intake harness keeps its closures.
  Its tests drive the unexported intake step, and `beamcli` imports `dobbyengine`, so those tests cannot call `beamcli`'s wiring.
  Moving them into `beamcli` would need an exported tick entry that only tests call.
  The contract between the two packages is pinned from the `beamcli` side instead: the real wiring turns a board into the `NoteView` values the triage rules read.
- `Post` is not covered: it reaches the nearest live orch through creel, which needs a live session.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
