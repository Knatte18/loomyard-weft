# fabriccli: copy the template hub in place of five fresh clones

Most scenarios in `internal/fabriccli` and `internal/hubreconcile` already copy a template hub built once per test binary.
A few `fabriccli` tests still built hubs of their own.

- `TestWorktreeSeam_CloneAndPullVerbs` built three hubs with `hubforge.NewHub`, each a full clone and hub walk.
  The test runs without `t.Parallel` because it installs a process-wide seam, so the three builds ran one after another before any parallel test started.
  It now takes three copies of the plain `"."` template, still before it installs its worktree seam.
- `TestCommand_HubWithoutItsBoltNamesTheResetClone` built a fresh hub for each of its two two-repository cases.
  Both now copy the same template.
  The subtests still pass with their assertions on the hub path and the clone commands the refusals name unchanged.
- `TestCommand_PullHubFromATaskPair` was the only test in the package that used the one-pair template.
  It now copies the plain template and adds its own pair with `hubforge.AddPair`.
  No other `internal/fabriccli` file passes `Pairs` or `hubforge.TemplatePairSlug` any more, so the binary builds no one-pair template.

Every assertion stays as it was.

## Design decisions

- `internal/hubreconcile` is unchanged.
  Its two templates hold different start states, one with a pair and one without.
  Merging them would add a pair-add or a pair removal to each test that copies the shared one.
- The `hubforge.CloneSecond` calls stay.
  Each stands for a second machine on the same remotes, so it must clone the first hub's own bares.
- `TestCommand_HubWithoutItsBoltNamesTheResetClone/OneRepository` keeps `hubforge.NewOneRepoHub`.
  No template holds a one-repository hub, and one build serves one test.
- `TestCommand_CloneAndReconcileOverAClonedHub` keeps its own bares, since the clone command is what it tests.

## Measurements

Each figure is from `internal/fabriccli` alone, run on one machine under `GOFLAGS=-p=8 -parallel=12`.
The machine was shared with other work, and its load average is named beside each run.
The figures were read from the author's own local runs of the package's integration tests and are not recorded in the repository.

| Run | Load average | Wall time | `go test` time |
|---|---|---|---|
| Base, first run | not recorded | 63.4 s | 61.8 s |
| Change, first run | 48–52 | 97.2 s | 97.2 s, 93.4 s on a second run |
| Change, second run | 39–53 | 55.3 s | 52.9 s |
| Base, second run, right after | 28–37 | 42.6 s | 37.4 s |

The package totals do not compare: across the last pair, the tests this change does not touch ran 1.3–3× slower under the higher load,
for example `TestCommand_MergeScenario` at 17.8 s against 8.4 s.
The subtests that now copy instead of building are faster even under that higher load:

| Subtest | Change (load 39–53) | Base (load 28–37) |
|---|---|---|
| `TestCommand_HubWithoutItsBoltNamesTheResetClone/TwoRepository` | 0.54 s | 4.56 s |
| `TestCommand_HubWithoutItsBoltNamesTheResetClone/TwoRepositoryWithUnpushedRecords` | 0.73 s | 3.95 s |

No package-level gain is claimed: the totals were not measured at the same load, so they neither show a gain nor rule one out.
The change lands anyway because the two subtests show a gain even under the heavier load,
and it removes three serial hub builds and a template build from the package, at no cost to any assertion.
`internal/hubreconcile`, whose code is unchanged, took 20.6 s on the base and 63.2 s on this change, at a load average of 39–49.
The base run's load was not recorded, so those two figures do not compare either.

## To check by hand

- Run the `internal/fabriccli` integration tests on this branch and on the base at the same low load,
  to see whether the package total improves.
  The package-level gain is unproven; only the two subtests above show one.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccli
