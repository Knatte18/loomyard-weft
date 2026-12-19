# Cut the git processes of loomcli, pairteardown and beamcli in production code and tests

`loomcli-pair-beam-git-cut` · Task · enhancement, git, gate, testkit · running · Code-Burler-Review

## Why

After the broad-flow rewrites, `lym gate report --since 2026-12-19` still shows
loomcli at about 7,100 git calls at tier1 and 6,300 at tier2, pairteardown at 4,100 and 3,800, and beamcli at 3,500.
Most git processes are started by production code.

## Change

- Per package, list the git processes a tier1 run starts, grouped by subcommand and by caller.
- Move reads onto the in-process go-git reader in `internal/gitrepo` where the caller goes through it,
  and give each fixture one shared hub per test binary where tests build hubs per subtest.
- In pairteardown and beamcli, fold narrow tests into a few broad flows, as 42172d7c2 did for the fabric engine.

## Done when

Each package's tier1 git calls fall by at least a third, with no rule left untested.

## How to run it

The change is wide: hand each package to its own subagent, then join their results.
