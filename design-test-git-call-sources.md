# Measure how much of the heaviest test packages git calls come from fixtures

`test-git-call-sources` · Task · research, testkit, gate · starting · Worktree-Create

The package costs `lym gate report` prints show git calls as the bulk of the heaviest test packages' cost.
`internal/fabricengine` still runs about 13 200 git calls after its restructure into a pure core and broad flow tests,
which suggests that building hubs for the tests, not the code under test, carries much of the cost.

## Question

For each of these packages, how many of its tests' git calls come from building fixtures,
such as hubs, pairs and repositories through `internal/hubforge` and `internal/gitkit`,
and how many from the code under test:
`internal/battencli`, `internal/fabricengine`, `internal/boardengine`, `internal/pairteardown`,
`internal/fabriccli`, `internal/beamcli` and `internal/landingshed`.
`internal/loomcli` is left out, since loomcli-test-restructure covers it.

Fixture git processes carry `gitkit.FixtureGitEnv`, which git's trace2 events record,
so the two can be told apart;
`internal/fabricengine`'s rig shows one way in its counting switch, `FABRICENGINE_TRACE2_ROOT`.

## Report

A report under `docs/research/`, following PATTERN-research-preamble, holding per package:

- git calls from fixtures and from the code under test, at the package's heaviest tier;
- the fixture builders, the code paths and the tests that account for most of each;
- a recommendation: one restructure of the shared fixture code, if fixtures dominate across the packages,
  or a restructure per package after the pattern of loomcli-test-restructure, if the code under test does.

No recommendation may replace git, a hub or a repository with a recording, snapshot or replay;
`pattern/PATTERN-test-stand-ins.md` forbids it.

## Caps

- One counting run per package, at its heaviest tier, by this run's agent through `lym gate test`,
  and at most one repeat of a package whose first run fails for a reason outside the package.
- Measurement code added for the count stays test-only and lands with the report, or is removed before it.
- No change to production code and no cut of a test.
