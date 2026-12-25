---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The code change is as proposed. The proposed wantSilent on the row AKeptOffRunKeepsAPeerWhoseRefusalReachesTheReportLate is not set: lostRequest (internal/gatecli/farmchoice_test.go) replaces e.request.stderr with its own channel, so the builder wantSilent reads stays empty whatever the run prints, and the assertion could not fail."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed sentence ends in \"either\", which follows a sentence about a failure of the code and so points at no negative statement. The committed line is the proposed one without that word."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## What changed

- F1, `internal/gatecli/farmroute.go`: `handOver` takes `granted`, the moment the farm attempt began, and keeps a peer whose farm is back on a connection made since.
  `placeRun` and `rerunOnPeer` pass it.
  Added the row `ALeaseWithdrawnByAListenerAlreadyReplacedIsAskedForAgain` to `TestPlacement`.
  Red-checked in tier0 with the new condition removed: it failed with requests `[1 0]` against `[2 0]`.
- F2, `internal/gatecli/farmchoice.go`: `namePassedOver` takes the route decision and names a refusing peer only while another host can take the run.
  No test: no existing assertion covered the line, and the wrong line loses nothing.
- F3, `internal/gatecli/detachfixer.go`: the stop path of `settleLiveFixer` names the files the earlier fixer changed when the card fixer is on.
  The description is the constant `earlierFixerChanges`, and `internal/gatecli/doc.go` states the behavior.
  Extended the rows `NoKitStopsTheStrand` and `FailedWaitStopsTheStrand` of `TestRunWithFixer`.
  Red-checked in tier0 with the new branch disabled: `FailedWaitStopsTheStrand` failed on the missing line.
  `NoKitStopsTheStrand` asserts the line's absence and was not red-checked.
- F4, `internal/gateslot/baseline.go`: the `SleepSlack` comment calls the base a sampled value.
- F5, `internal/gatecli/farmdoc.go`: a damaged build cache judges no code.
- F6, `docs/gate-farm.md`: the doc says when the repeat of a crashed run goes to the same farm machine.
- F7, `internal/gateslot/runlog.go`: the `ToolchainCrash` doc names the repeated crash.
- F8, `internal/gatecli/fixerchanges.go`: `contentDigest` reads `ENOTDIR` as no file.
  No test added: the case loses only the list in the report.

Each finding has its own commit, and each passed `lym gate test --guards` before it.
The two self-check fixes are two further commits.

## Self-check

- fix-code-consistency, LOW, the `runWithFixer` doc omits the card-fixer-off case: fixed as proposed, together with the same gap in `internal/gatecli/doc.go`.
- fix-code-correctness, LOW, the same `runWithFixer` sentence: duplicate of the line above, fixed.
- fix-proposal, LOW, "either" in the F5 sentence of `internal/gatecli/farmdoc.go`: fixed as proposed.
- fix-proposal, outside its lens, the F3 sentence in `internal/gatecli/doc.go` has no exception: duplicate of the first line, fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
