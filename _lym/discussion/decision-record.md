## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Measure with the git census; leave internal/gitrepo to git-reads-in-process

Decision: The six census calls are allowed as asked, one package each at tier1, before on the base and after on the final commit, with --host local because the census writes a local file. This run cuts git at the callers in loomcli, pairteardown and beamcli and in their fixtures, and does not edit internal/gitrepo; a read that only gitrepo can serve goes into a board note for after git-reads-in-process lands.

Rationale: git-reads-in-process owns internal/gitrepo; two runs editing the same methods would conflict at landing.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
