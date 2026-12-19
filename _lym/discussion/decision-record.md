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

### Added after Discussion (parent, 2026-12-19): Land the in-scope cuts; production git goes to separate tasks

Decision: Option (a): land the 28-29% cuts in pairteardown and beamcli and the loomcli template cut, below the one-third bar. One more census call on pairteardown at the final commit is allowed to measure its after figure. Items (1)-(3) are filed by the orch as separate tasks, so this run files no notes for them.

Rationale: The rest of the git cost lives in landingshed, hubforge and fabricengine, outside this run's touches and partly under git-reads-in-process; a separate task per area keeps runs from colliding.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class scope, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - per-package-git-listing-absent (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-9a72a6 -->
- Ruled by arbiter on 2026-12-19, on finding F3, at round 1 at Code-Bouncer of run loomcli-pair-beam-git-cut: Dropped as a deliverable. The per-package listing was the measurement step that chose the cuts, made by the allowed census calls and acted on in the record's second added entry, so the fixer changes nothing.
<!-- /lym:ruling arbiter-r1-9a72a6 -->
