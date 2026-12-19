## Goal

```markdown
## Problem

On 2026-12-19 at 18:34-18:37, `testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/loomcli` grew from 1.3 GB to 6.8 GB on Neve,
filled the user slice's 16 GB swap and hung the machine.

- `cmd/testtiming/redundancy.go` passes every package of the module as `coverpkg`.
- `internal/testcover/runner.go` `RunAlone` keeps the full parsed profile, zero-count blocks included, in `run.Profile`.
- `measurePackage` in `redundancy.go` holds one such result per test of the package,
  so memory grows with tests × blocks of the whole module.

## Scope

1. Per test run, keep only the covered positions of the measured package's blocks and drop the full profile at once,
   so memory grows with the package's own blocks, not the module's.
   This holds on whichever machine runs it, Septim included.
2. Allow at most one redundancy measurement at a time on a machine, through a file lock; a second waits for the first.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Keep the module-wide column with compact block indices

Decision: Take (b): keep the Contained module-wide column; store each test's module-wide covered blocks as int32 indices into the profile's block order, with no zero-count blocks and no strings.

Rationale: The column is a documented safety signal for prunes; compact indices cost a few hundred KB per test against about 25 MB now, which removes the runaway that hung Neve.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
