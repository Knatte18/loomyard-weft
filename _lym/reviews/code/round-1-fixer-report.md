---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: deferred
    reason: "No farm run of the ten .NET fixture tests exists yet. `lym gate test --host farm --tier 1 --all` ran no test (the Go compiler on septim ended with a segmentation fault), and `lym gate test --host farm --tier 2 --all` is refused for a run agent, whose tier2 call must name a package. Closes when the parent or operator gets both whole tiers run on the farm from a session allowed to, or records that the in-tree tests are the proof. The change description now reports both calls."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed sentence was applied first, and the self-check showed it wrong twice: the kept closing line said tests skip as they would on this machine, though dependencies this machine holds are left out with the lacking one; and a Go extra's lacking module is first fetched with `go mod download`. The text now says a language's dependencies are all left out when this machine cannot send every one, and that tests needing them skip even when this machine holds their own."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F1: `## Design decisions` of the change description now says what a failure of an extra language does on this machine, on the farm and at the frame cap.
- F2: `## Verification` of the change description reports the two farm calls.
  I passed `--all`, since the decision entry asks for whole tiers, and the tier as a number, which the flag takes.
  The tier1 call ran the installed `lym` (revision `ca3938339`, which lacks this change) on septim, and the compiler fault ended it while building the `internal/shedengine` tests.
  None of the ten tests ran or skipped.
  No other farm call was made.
- F3: two rows in `TestRunSession` (`internal/farmserve`), one with a Go stream and a dotnet stream and one with the dotnet stream alone.
  The session helper sets no RAM root, so the rows set `session.root` to a temp directory.
  After the self-check, `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` (`internal/gatecli`) pins the order the caller writes.
- F4: `decodeConfig` refuses a language listed twice in `gate.farm.toolchains`, with a row in `TestLoadConfig`.
  The scoper refusal, read in `decodeConfig`, gave the shape.
- F5: `docs/gate-farm.md`, see the disposition.
- F6: `farmDependencies` drops the language from the frame-cap refusal.
  After the self-check, `internal/gatecli/farmdoc.go` names the other languages' dependencies too.
- F7: `docs/overview.md` names `gate.farm.toolchains`.
- F10: removed the nil-spool branch, the nil check in `discardToolchainStreams` and the comment's nil clause.
  A search of `internal/farmserve` found `update_test.go` as the one spool-less builder, which now gives a spool.

## Red checks

- `TestRunSession/EachDependencyStreamIsKeptInItsLanguagesCache`: failed with the extra streams read before the run language's, with no result and neither file kept.
- `TestRunSession/AnExtraStreamAloneIsReadAheadOfTheTree`: failed with an empty stream ending the loop (`break` for `continue`), with no result and no package file.
- `TestLoadConfig/a_farm_toolchain_listed_twice`: failed with the refusal disabled, `error = <nil>`.
- `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree`: failed with the extra archives written first, each stream holding the other's file.

## Gate

- `lym gate test --host local --tier 0 --tier 1 ./internal/farmserve ./internal/gateslot ./internal/gatecli`, run before the commits: 1794 passed, 3 failed, 3 skipped.
  The failures are `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and two of its rows.
  The row that printed a cause shows the test's own farm refused the apt lock while installing `libicu-dev`; the other row timed out.
  The decision record leaves that apt lock failure to the task `farm-test-apt-lock-denied`.
- The self-check's changes after that run are one new test, which passed in a filtered tier1 run, and doc text.

## Self-check

- fix-code-correctness: returned no findings.
- fix-consistency, LOW, the test list in `## Verification` missed this round's tests: fixed.
- fix-affected-set, LOW, `farmdoc.go` did not name the other languages' dependencies: fixed.
- fix-proposal, MEDIUM, F5's closing line was false for dependencies this machine holds: fixed.
- fix-proposal, MEDIUM, F5's "cache lacks" was false for a Go extra: fixed.
- fix-proposal, MEDIUM, no test pinned the caller's stream order: fixed.
- fix-proposal, LOW, F1 missed that an extra distribution the listener cannot send closes the farm connection: fixed.

## Disputed

None.

## Deferred

- F2: the farm proof is still missing.
  It needs both whole tiers run on the farm by a session that may run tier2 whole, or a parent record that the in-tree tests are the proof.

## Rulings

None.
