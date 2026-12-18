# One-repository hub templates; three git-heavy packages on templates

This change covers the first two parts of the hub-template restructure.
Part 1 adds one-repository templates to `internal/hubforge` and moves `internal/fabricengine` onto shared templates.
Part 2 moves `internal/pairteardown` and `internal/landingshed`.
The tests of these three packages now copy hubs from templates built once per test binary,
where before most of them built their pairs in each test.

## One-repository templates in hubforge

`hubforge.Shape` gains an `OneRepository` mark.
A `Registration` whose base shape carries it builds its template the way `NewOneRepoHub` builds a hub.
The code bare alone is copied into the template root as the one origin,
and the single-repo clone seeds the records and the board into it.

A one-repository board keeps its branch under origin's records namespace, never under `refs/heads/`.
Two template steps change for that board, on a branch only a one-repository template takes:
- The build's check that the board's HEAD is its upstream tip reads the ref the board's branch merges from (`branch.<b>.merge`).
- A copy's force-push of the folded `.lym-warp` binding names that ref (`HEAD:<ref>`).
  With `HEAD` alone, the command-line refspec overrides the configured push refspec,
  so the push would force the board commit onto origin's `refs/heads/main`.
The template stores the refspec at build time, so a copy runs one push as before.
A two-origin build or copy runs the same git commands as before.

The mark is part of the shape's name.
`CopyHub` and `SharedHub` therefore refuse a one-repository shape, and the closed set of `Shapes()` is unchanged.
`NewOneRepoHub` stays for a one-off hub and for a hub on a code branch other than `main`.

`TestCopyRegistered_CopyHoldsTheBuildAndIsolatesWrites` is now a table with a two-origin row and a one-repository row.
The one-repository row asserts:
- the copy's code, records and board clones fetch from one origin under the copy's root;
- the board is clean against its upstream;
- origin's `refs/heads/main` is still the code bare's commit;
- no file of the copy names the template root.

## The three packages

Every test that writes to its hub takes its own copy.
A registration exists only where at least two tests or table rows copy it.
No template holds a second clone: `squashBoardFlow` in `broadsquash_test.go` and `TestReadRunPulled` in `runread_integration_test.go` still call `hubforge.CloneSecond` in their own test.

- `internal/fabricengine`
  - About twenty tests and rows that started from one plain pair now copy the closed one-pair shape under `hubforge.TemplatePairSlug`.
  - Four registrations hold the start hubs that several tests share:
    - a pair with upstreams set, for the sync tests and the twelve anchored-push rows;
    - a pair with a pushed run record, for the takeover and lock tests;
    - a pair under the branch prefix `me/`;
    - the one-repository base, for the two one-repository flows that called `NewOneRepoHub`.
  - Every copy goes through `copyBroadShape` or `copyBroadRegistered`.
    Template builds add pairs through `addBroadPairWith`, which now takes a `testing.TB`.
  - The fixture builder call sites fell from 66 to 65, so `builderCallCap` is lowered to 65.
  - The test types `syncPair` and `broadTakeoverHub` already existed, and they stay.
- `internal/pairteardown`
  - Tests that start from one plain pair copy the one-pair shape.
  - The orphan-removal steps of `TestRemoveOrphanPair` each copy one registration whose pair holds local work.
    These steps now run in parallel on copies of their own,
    so the step whose archive-tag push is refused no longer has to run last.
  - The hand-over and live-session fixtures are split into an add and a wiring step,
    so a test can wire a pair the template already holds.
- `internal/landingshed`
  - The rows of `TestFinalize_RemovesIgnoredLeftoversOfADeletedDirectory` that commit the plain tracked files
    copy one registration that commits them and then adds the `task` and `parent` pairs.
  - The row with other tracked files and `TestFinalize_OverRealHub`, whose steps land in turn on one hub, stay built per test.

`internal/hubforge/doc.go` and the Hub fixtures section of `pattern/PATTERN-test-isolation.md` describe the one-repository base.
The outcome of the `test-git-call-sources` study, in its preamble and its index entry, names this work for the three packages.
Both still read `status: open`.
They keep the git-lookup item and leave the `internal/battencli` and `internal/fabriccli` restructure to `batten-fabric-test-restructure`.

## Measured git processes

One run of the three packages' unit, integration and heavy tests together was made before the first change at `b8263aaa3`.
Another was made on the final change.
Both ran on host `neve` and on the same base, with no catch-up between them.

| package | git_calls before → after | processes before → after | sleep_seconds before → after | target fall | measured fall |
|---|---|---|---|---|---|
| `internal/fabricengine` | 10,608 → 8,402 | 10,611 → 8,405 | 0 → 0 | 2,000 | 2,206 |
| `internal/pairteardown` | 5,244 → 4,576 | 5,253 → 4,585 | 1 → 0 | 1,250 | 668 |
| `internal/landingshed` | 2,845 → 2,194 | 2,845 → 2,194 | 0 → 0 | 650 | 651 |

The before figures were measured at 2026-12-18T12:04:15+01:00 on `neve`, and the after figures at 2026-12-18T12:15:17+01:00 on `neve`.

`internal/fabricengine` and `internal/landingshed` meet their targets.
`internal/pairteardown` falls short by 582.
One census run of that package on the final tree, with `-parallel 1`, counted the fixture git processes built through production verbs in tests whose hubs stay built per test:

| test | fixture git processes | why the hub stays per test |
|---|---|---|
| `TestRemoveBenchPairs` | 408 | its slugs are what the task-prefix match tests |
| `TestPushRun_HandsOverOnATakeover/ATakeoverOnAPairsRecordsBranch` | 349 | its later steps each add a pair to one shared hub |
| `TestHandOverOwnedElsewhere/HandOversThatEndWell` | 175 | its later steps each add a pair to one shared hub |
| `TestEndSession_LoopHandOverAndGoneWorktree` | 118 | its later steps add pairs to one shared hub |
| `TestReadRunPulled` | 90 | its second clone follows a status write of its own |
| `TestRemovalsOfAReviewPair` | 88 | each row's slug is its origin branch |
| `TestReadRun_ListingAndCache` | 60 | its later steps add pairs |
| `TestRun_RemovalsEndTheSessionAndRemoveThePair` | 59 | its later steps add pairs |
| `TestPushRun_StopsShortOfAHeldRecordsCommit` | 59 | its beam pair is needed by this test alone |

Those come to 1,406.
The measured fall plus 1,406 is 2,074, over the 1,250 target, and the measured fall alone is over half of it.
No cost baseline was raised.

## Merge danger

**Door:** two-way
**Blast radius:** tests
