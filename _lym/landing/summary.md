# Move landing and fabric decisions into table-tested pure functions

The decisions that `landingshed`, `fabricengine`, `fabriccli`, `pairteardown` and `gitrepo` made while reading
git or a hub are now pure functions with table rows, and each package's main paths have broad flows over real repositories.
No verb is meant to behave differently, and refusals that moved keep their words.

The aim was to cut the test code, and **this change does not: test lines rise from 59900 to 63546.**
Old tests stay wherever a row or flow does not hold everything they check, along with most of the stand-ins they build on.
A second cut of `landingshed`, `pairteardown`, `fabriccli` and `gitrepo` is left to a later change.

## What changes

- `internal/landingcore` is a new standard-library-only leaf holding the decisions of Finalize, PR review,
  the fixer and ahead-align. `internal/landingshed` reads the facts and acts on the answer.
  Where reads follow one another, the answer says which read is due next, so Finalize reads no more than before.
- The destroy gate's ownership checks, the host git and records choices, and the anchor and remove rules
  move into `internal/fabriccore`.
- `pairteardown` and `gitrepo` keep their new pure functions inside the package.
- `landingshed`, `pairteardown`, `fabriccli` and `gitrepo` each get a `broadrig_test.go`, broad flows
  and a cap on fixture-builder calls.
  `gitrepo`'s per-operation tests are partly folded into its flows.
- The `landingshed` flow covers a local landing alone.
  The ledger hand-off, gate pass, batch take and narrowed gate have no flow; their existing tests stay.

## Figures

Test lines and top-level test functions, before on the merge base and after as the branch stands:

| Package | Lines before | Lines after | Tests before | Tests after |
|---|---|---|---|---|
| `internal/landingshed` | 16244 | 16413 | 135 | 136 |
| `internal/fabriccore` | 13154 | 13864 | 148 | 153 |
| `internal/fabricengine` | 6773 | 6773 | 33 | 33 |
| `internal/fabriccli` | 7667 | 7697 | 37 | 38 |
| `internal/pairteardown` | 6614 | 7085 | 45 | 46 |
| `internal/gitrepo` | 9448 | 10012 | 78 | 72 |
| `internal/landingcore` | — | 1702 | — | 35 |

Tier1 git calls, with the tests run and start time of each measuring call.
The after calls predate the last fixes to the tests and code.

| Package | Calls before (tests, start) | Calls after (tests, start) |
|---|---|---|
| `internal/landingshed` | 1131 (1166, 20:33:08+01:00) | 1177 (1169, 11:40:36+01:00) |
| `internal/fabriccore` | none | none |
| `internal/fabricengine` | 5084 (97, 20:34:00+01:00) | 5490 (130, 11:40:51+01:00) |
| `internal/fabriccli` | 2825 (309, 20:34:45+01:00) | 3156 (284, 11:41:19+01:00) |
| `internal/pairteardown` | 1980 (344, 20:35:43+01:00) | 2671 (454, 11:41:52+01:00) |
| `internal/gitrepo` | 3615 (420, 20:36:03+01:00) | 3638 (446, 11:42:03+01:00) |
| `internal/landingcore` | — | none |

The cause of the rise in `fabricengine`'s tests run and git calls, with its test lines unchanged, is not established.

The recorded test-count baselines were raised for these additions:

- `landingcore`: a new package, with its tables and leaf import test.
- `landingshed`: the local-landing flow and its subtests.
- `fabriccore`: the ownership, host git, rescue, engine read, owner archive, anchor and remove tables.
- `fabriccli`: the pair-life flow and an anchor subtest.
- `pairteardown`: the rule table and the ended-pair flow.
- `gitrepo`: the push rule and error tables and the family flows.

Redundancy report summary lines, from runs made before the deletions.
Their test counts are the report's own, not the top-level counts in the table above.
The candidates of each are listed in `docs/benchmarks/test-cut-landing-fabric.md`:

- `redundancy: internal/landingshed (136 tests)`
- `redundancy: internal/fabriccore (153 tests)`
- `redundancy: internal/fabricengine (33 tests)`
- `redundancy: internal/fabriccli (37 tests)`
- `redundancy: internal/pairteardown (47 tests)`
- `redundancy: internal/gitrepo (85 tests)`

## To check by hand

- **Merge with `main`.** A trial merge conflicts in `cmd/lym/filelength_test.go`, `docs/research/README.md`,
  `docs/research/no-fake-other-modules.md`, `pattern/PATTERN-leaf-packages.md`,
  and in `finalize.go`, `finalize_batch.go`, `finalize_gather.go` and `finalize_preverify.go` of `internal/landingshed`.
- **Removed assertions.** On a diverged `Pull`, the checks that the error holds no `fatal:` and names the `git -C` hint
  are gone on purpose, as are `TestRemoteURL`'s remote-name check
  and the absent-text checks of deleted `TestChangeAnchor` rows.
  `TestRemoteFailurePaths` still holds that a `Pull` with no remote leaks no `fatal:`.
- **Lock flow concurrency.** Compare the writer pairs and child pushes of `TestRemoteRefsLockFlow`
  in `internal/gitrepo/flows_integration_test.go` with the tests it replaces.
- **Comments in `internal/gitrepo/pull.go`.** Check that what they say about raw stderr is true of the code.
- **Refused reads in remove.** Check in `internal/fabriccli/remove_test.go` that a failed origin reconcile
  and a failed local board read each stop before the teardown.
- **Stand-in research.** Check what `docs/research/no-fake-other-modules.md` and its index entry
  claim about the stand-ins against the test files.
- **Push tracking ref.** `moveTrackingRef` in `internal/gitrepo/pushdestination.go` must keep
  the in-process tracking-ref write that `main` added; the trial merge takes this file cleanly.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
