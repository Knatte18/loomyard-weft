---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

F4 and F5 are `decision`-class findings held by the parent; this report leaves them out.

## Changes

- F1 (`6568cb6a1`): `envconfig.reservedPrefix` is now exported as `ReservedPrefix`, and `LoadConfig` uses it.
  The farm test's `lymVariablePrefix` is deleted, and `callEnv` tests `envconfig.ReservedPrefix`.
  `go vet ./internal/gatecli` is clean.
- F2 (`ee828d49a`): `listRuns` sets `listingKept = false` when `dropsHeldRun` finds a named run the last listing held missing from the narrowed read, so the next tick lists every run.
  New row `a named run the read leaves out is listed again by the next tick`.
  Red-checked: with the `dropsHeldRun` block removed it failed (the run stayed out of the listing).
- F3 (`ee828d49a`): four rows, `ReadsEveryRunAfter<ATickThatOwesEveryRunAFullPass|NoWatchToTakeChangesFrom|ATickThatHeldItsScheduling|AFullListingThatFailed>`.
  The held-scheduling row sets `adoptHolds` on the pass harness, so no loop harness was needed.
  The existing failed-RunsOf row shares the new `failingTick` helper.
  Red-checked, each failing alone with its code broken: `d.owesAll` removed from `listRuns`' condition, the `WatchChanges{All: true}` fallback for a nil `changed` removed, `listingKept = err == nil` made `true`, and the `!scheduling` reset of `listingKept` in `tick` removed.
- F10 (`ee828d49a`): row `a named run the last listing lacked joins the kept runs`.
  Red-checked: with `mergeListing`'s append loop removed it failed.
- F11 (`ee828d49a`, `cd0e26485`): the `WatchChanges.All` doc, the `Deps.Watch` doc and the `doc.go` paragraph name the hibernate request.
  The `doc.go` paragraph and the `listRuns` doc also name a read that leaves out a held run as a cause of a full listing.
  The `Deps.Watch` doc was a twin the self-check found.
- F6 (`ab804ad20`): `NewRunListing` takes the board entries its caller read, and `DobbyRunsOf` passes its `entryOf`.
  The listing drops its own `ReadTasks`.
  Verified that `geom.BoardDir` is `fabriclayout.BoardDir(prime.HubPath)` in production (`internal/hubgeom/dobbygeom.go:55`).
  `ReadOwners` still decodes `board.json` a second time, which the review's fix did not ask to change.
- F9 (`ab804ad20`): `TestRunListing_ReadsEveryRunAgainstItsFirstBoltReading` drops the `ReadRun` comparison.
  It asserts a done entry reads `BoardDone` true and `Released` false.
  Red-checked at tier 1: with the listing's board lookup returning no status it failed (`BoardDone false, Released true`).
- F7 (`9953d0892`, `f0a67eccc`): after the board write, the test asserts that the change holds no run slug.
  The self-check found the assertion could flake, since `fswatch` coalesces nothing and `os.WriteFile` raises several events.
  The test now stages each file and renames it into place, so a change is one event.
  Red-checked after that change: with `clear(s.changedRuns)` removed from `take` it failed (`{All:true Slugs:[a]}`).
  The test also passed 30 runs in a row.
- F8 (`f2cebf86d`): subtest `a tick after a watch change naming one run reads that run alone` in `TestRun_LockOwnerAndWakeups`.
  Red-checked: with `d.changed` no longer assigned from the watch it failed.

A gate finding then flagged the `Deps.Watch` doc as a comment wrapped mid-sentence.
It is now two sentences on two lines, in `internal/dobbyengine/loop.go`.

All gates green after the last fix: tier 0 on `dobbyengine`, `beamcli`, `envconfig`, `battencli`, `pairteardown` and `gatecli`, and tier 1 on `pairteardown`, `battencli` and `beamcli`.

## Self-check

- fix-code-correctness, LOW: the F7 assertion could flake on a second event for the run's status write. Fixed differently from its suggested drain: each write goes through a rename, so there is one event.
- fix-code-correctness, LOW: a run that really left costs one extra full listing. No change, since the review asked for that behaviour and the cost is one listing per departure. Not a defect.
- fix-consistency, LOW: the `Deps.Watch` doc omitted the hibernate request. Fixed in `cd0e26485`.
- fix-proposal, MEDIUM: the same F7 flake risk. Fixed as above.
- fix-proposal, LOW: a run that left costs one extra full listing. Same disposition as above.
- fix-proposal, LOW: tests that pass `Geometry{}` read the board from an empty directory. No change, since those tests passed under tier 1 and production sets the same path.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
