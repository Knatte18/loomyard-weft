# Test the intake board seams over a real board

`dobbyengine`'s intake tests feed hand-written values through the `Level`, `Notes`, `EntriesCreated` and `Post` seams of `intakeHarness`.
Nothing in `beamcli` exercised the code that fills those seams, `hubIntakeDeps`.
This change adds a tier1 test there that reads a real board, written through `boardengine`'s own writers, and records the gap in the stand-in inventory.

## What changes

- New `internal/beamcli/dobbyintake_integration_test.go`, `TestHubIntakeDeps_ReadsTheBoard`.
  It copies a `hubforge` hub, sets the prime's `beam.autonomy` to `full`, and writes entries of every kind with `UpsertTask`, `SetStatus` and `ImportIssue`.
  It then drives the seams `hubIntakeDeps` fills:
  - `Level` returns the prime's level.
  - `Notes` lists only open bug notes, each with the level its chain resolves to:
    inherited from the prime, set on the note, or unread for a value the key does not take.
    An imported outsider issue's note carries its outsider mark.
    Bug tasks, non-bug notes and done notes are absent.
  - `EntriesCreated` names every entry, and each listed note's creation time equals the one it names.
- `docs/research/no-fake-other-modules/mail-board.md` gains two rows:
  - the `intakeHarness` `Level`, `Notes`, `EntriesCreated` and `Post` closures, with the route to move those cases onto `beamcli` through `dobbyengine.Run`;
  - the `List` closure, which needs `hubissues` over open-issue answers recorded in the `ghrec` stand-in, whose scenarios drive a pull request client today.

## Design decisions

- The test reaches the real `boardengine` writer and reader, with no stand-in for another module.
  Only the GitHub boundary is replaced, through `boardkit.InstallReplay`.
- The GitHub half is not in this change.
  It adds no tier and no real-GitHub test, and leaves `trustServer` in `internal/hubissues/hubissues_test.go` and `fakeInbox` in boardcli's tests in place.
  Real GitHub reads need the network tier, which is not on `main` yet, and a test repository and token.
- The trust verdict of `unrecordedOpenIssues` is not tested here, since it needs the `List` closure's GitHub answers.

## To check by hand

- `internal/dobbyengine/intake_test.go` still uses its hand-written `intakeHarness` closures.
  The cases did not move onto the real `beamcli` wiring, so the `Level`, `Notes`, `EntriesCreated` and `Post` stand-ins remain in `dobbyengine`;
  the new `beamcli` test covers the board side of `Level`, `Notes` and `EntriesCreated` only.
- Run `TestHubIntakeDeps_ReadsTheBoard` at tier1; this description does not report a run of it.

## Merge danger

**Door:** two-way
**Blast radius:** tests
