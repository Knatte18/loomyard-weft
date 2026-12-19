# Cut the test git processes of loomcli, pairteardown and beamcli

The integration tests of `internal/loomcli`, `internal/pairteardown` and `internal/beamcli` start fewer git processes.
They add fewer pairs, taking them from prepared hub templates,
and `internal/beamcli` folds narrow tests that each built their own pairs into one flow over one hub.
Production code does not change.

Git processes of one run of each package's integration tests, one test at a time, counted from git's trace2 events,
before and after the change:

| package | before | after | change |
|---|---|---|---|
| `internal/pairteardown` | 3,452 | 2,448 | −29% |
| `internal/beamcli` | 2,598 | 1,855 | −29% |
| `internal/loomcli` | 5,447 | 5,058 | −7% |

Three subtests of `TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod` reject the trace flags,
so their git is missing from both `internal/loomcli` counts.
The `internal/beamcli` after figure was taken before the owner archive test gained one `git tag -d` call.

## What changes

- `internal/loomcli`:
  the local landing and parent push flows copy the queue hub template, whose pairs carry the same committed work,
  in place of a four-pair template built for them alone.
  The await tests copy the pair hub and push its prime branch, in place of a template that only made that push.
- `internal/pairteardown`:
  a primed pair template, the plain pair hub pushed once with a code and a records commit origin lacks,
  replaces the pair each hand-over step added, pushed and committed itself;
  the orphan pair steps copy it too, so the template of a pair with local work goes.
  The review pair and bench removal tests copy the plain pair hub, and the bench removal runs over one task's four bench pairs and a pair that only shares the task's prefix.
  The run cache step reads the template pair in place of adding one.
- `internal/beamcli`:
  the dobby run readings, reached-parent and land outcome readings, pair-at-its-anchor readings, landings count
  and the relay's run state of an awaiting Bouncer run become one flow, `TestDobbyRuns_ReadsEveryRunOfOneHubAndTheRelaysRunState`,
  over one hub with a pair only for the runs whose assertions read one: 7 pairs in place of 17.
  The intake deps test copies the task hub, the beam land deps test copies the beam hub,
  and the owner archive test runs both archives over one beam hub copy, so two templates go.
- `docs/research`: the git call study and its index entry record these cuts.

## Design decisions

- Every rule a folded test pinned stays asserted:
  - pairteardown's run-at-Land hand-over is held by the owed-commits step, whose local record now stands at Land;
  - its local pause intent notice is asserted in the inside-the-pair step;
  - a bench pair with nothing to archive is the second call's `archived` pair.
  - In beamcli, `PairPresent` is asserted on each run whose land readings the dobby flow compares,
    and each archive is checked as its exact tag set, with the prime's tags deleted from the origin before the beam's.
- Much of the remaining git cost sits in production code outside these packages:
  `landingshed.Finalize`, the fabric engine's pair add, and its landing reads and fetches on the push path.
  The code under test starts 1,174 git processes in `TestFinalizeQueue_RunsLandOverOneHub` alone.
  The tests' own fixture git also remains in the after figures.
  The production cost, and moving reads onto the in-process reader in `internal/gitrepo`, are left to separate changes,
  so this change stays below a one-third cut in each package.

## To check by hand

- `internal/beamcli/ownerarchive_integration_test.go`:
  both archives run over one hub copy, where only the tag deletion between them keeps the prime's tags
  from masking a beam that also archives the prime's pairs.
- `docs/research/test-git-call-sources.md` and its entry in `docs/research/README.md`:
  compare the recorded outcome of the study with the `internal/pairteardown` and `internal/beamcli` cuts.

## Merge danger

**Door:** two-way
**Blast radius:** tests
