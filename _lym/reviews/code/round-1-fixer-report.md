---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The pusher part is as proposed. The dobby releases once a sleep has lasted 5 s, not before a sleep of a named length or longer: the probe interval is 30 s and any watch event cuts a sleep short, so a release at the start of the sleep could decode every index again on each tick of a busy hub."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- **F1** (`internal/gitrepo/gogit.go`): the first object lookup of a read now levels the index, through `prepareLookup`, and `HashesWithPrefix` is overridden like the other lookups.
  The kept sync error is returned after `read`.
  The fix's unverified claim holds: in go-git 5.19.1's filesystem object storage, the only other paths to the index are `DeltaObject` and `PackfileWriter`, which only write packs, and no `readGoGit` closure does.
  Docs and `PATTERN-gitrepo-client-boundary` updated.
- **F2** (`internal/gatecli/detachfront_integration_test.go`): new test `TestFrontRun_HoldsNoPackIndexWhileItWaits`.
  The launch stand-in reads a packed commit, since the front's own tree-identity read runs the git CLI.
  The package's test-count baseline was raised with `lym gate baseline raise`, with the reason.
- **F3** (`internal/runpusher/run.go`, `internal/beamcli/dobbysleep.go`): the pusher releases before each wait, and the dobby 5 s into a longer sleep.
  The sleep moved to its own file, since `dobbydeps.go` may not grow, and its ratchet entry was lowered to 1113.
  No test covers the two call sites, and no saving is claimed for the dobby.
- **F4** (`internal/logger/retention.go`, `cmd/lym/heapsignal_unix.go`): `logger.HeapReportFileSuffix`, and the sweep groups a report with its trace.
- **F5** (`_lym/landing/summary.md`, `internal/gitrepo/gogit_test.go`): the fixture's pack now holds the commit the test reads, so the figures include the offset map (83 bytes per object).
  `packIndexMinBytesPerObject` is raised to 64.
  The tenth-of-a-second line is gone.
- **F6** (`internal/gitrepo/gogit_test.go`): each case releases before it measures its starting heap; the two logged 1603 and 1626 KiB.
- **F7**, **F8**: the comments corrected.

Red-checks, each run through `lym gate test --tier` and then restored:

- `TestObjectStore_ReleaseReturnsPackIndexMemory/IdleStore`, with the new ref poll, failed on the unfixed store: 4701216 bytes live after the release, at most 2696208 wanted.
- The same test's index-held bound failed with the index dropped after each read, in both cases.
  Its parent-count assertion failed with `CommitParents` returning no parent, in both cases.
- `TestFrontRun_HoldsNoPackIndexWhileItWaits` failed with the release removed from `front.run`: 11494360 bytes while waiting, at most 4635560 wanted.
- `TestSweep_CountBoundKeepsNewestGroupsWhole` failed with the suffix match removed: the doomed trace's report was still on disk.
- `TestGoGit_StandaloneRepo/a_read_is_retried_when_its_object_was_packed_while_it_ran` failed with the retry removed: object not found.

## Self-check

- fix-code-correctness, MEDIUM, the retry step no longer reached the retry: fixed as proposed, and red-checked.
- fix-code-consistency, MEDIUM, sentences still saying the next read decodes again: fixed as proposed.
- fix-code-consistency, LOW, the test message naming a pre-read rebuild: fixed as proposed.
- fix-proposal, LOW, the dobby could release and decode about once a second: fixed with my own change, the release 5 s into the sleep.

## Disputed

## Deferred

## Handed to the parent

## Rulings
