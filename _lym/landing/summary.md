# boardengine tests: share fixtures to cut git process starts by 24%

`internal/boardengine`'s tests were among the costliest test runs in the repository,
and most of their git processes came from fixtures, shared hub builds included.
This change shares and copies fixtures so that more cases walk one hub.
No production code changes.

Tier1 git processes for the package fall from 5,382 to 4,090.
The aim was to halve them, and this falls short of it with no check dropped to close the gap:
3,128 of the processes are in the code under test and shared hub builds, beyond what a test rewrite reaches.
The figure also holds the folded sync test and the dropped status push row below.

## What changes

- The hub-scope reconcile cases share one hub of eight pairs and one reconcile, in place of two hubs with thirteen pairs between them.
- The failed-push case joins the Bolt replay reconcile case, on one hub.
- The one-repository Bolt replay case takes its other machine from a plain clone of the origin, not a second wired hub.
- The run-scope reconcile case runs on a registered two-pair hub.
- The owner-write fixture is built once per prime owner per test binary.
  Each test copies it and repoints the copy's absolute git paths, which starts no git process.
- `TestSync_CommitsEveryFileTheRenderOfABoardWriteMade` is folded into a step of `TestSync_Scenario`.
- `gitkit.CommitOnBare` writes its commit with one `git fast-import` in place of a clone, commit and push.
  Every package that calls it gets this: no receive hook of the bare repository runs, and the branch must already exist.

## Checks dropped or moved

- The `raddlefile`, `raddleback`, `pruned` and `removedraddle` reconcile rows are gone.
  The rules they judged are tier0 rows of `TestFinalizeEntered` and `TestEndedRuns` in the fabric core,
  and the remaining rows still show the engine reading a pair's own run record and origin's board history.
- The landed pair's reconcile no longer asserts `repo_advanced` for the Bolt.
  The shared hub holds a local-only board commit, so that reconcile replays the Bolt instead of fast-forwarding it.
  The Bolt replay case asserts `repo_advanced` at origin's head.
- The earlier-snapshot flag is asserted on the `removed` pair's request, in place of a pair of its own.
- `TestBoard_SetStatusPushed` keeps only its unreachable-origin case.
  `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` now asserts the successful push:
  status on origin and locally, with no backoff.
  It does so only on an origin that has moved.

## To check by hand

- That the copied owner fixture repeats none of the template's path literals (`newOwnerFixture`,
  `internal/boardengine/ownerset_integration_test.go`).
- That no test copies a registered hub with the Bolt replayers already installed
  (`boardkit.InstallReplay`, in `internal/boardengine`'s integration tests).
- The owner fixture's repointing on Windows, which relies on the origin URL being written with forward slashes.

## Merge danger

**Door:** two-way
**Blast radius:** tests
