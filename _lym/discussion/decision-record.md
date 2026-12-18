## Goal

```markdown
## Seen

After batten-fabric-test-restructure, `internal/battencli` still started 9,300 tier2 git processes, and its fixture git is already on shared templates: the bulk is the code under test. The census on that run named `TestWorktreeCreate_ForksFromTheBeam` (587 code), `TestBattenIntegration_RowsSeedChild` (553) and `TestBattenIntegration_RowsFourRowRun` (480) as the heaviest.

## Idea

Fold repeated verb runs in those flows into fewer broad tests, or move the decisions they repeat to tier0 rows, and count again with `internal/testkit/costkit`s `-costkit.git-census` flags.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): One local after-census call, no before run

Decision: Run the one after-census call as planned: lym gate test --tier 2 --host local --no-carry ./internal/battencli -- -parallel 1 with the two costkit census flags writing to the worktree's .lym/scratch. Use the entry's census on 9c7c8085e (587, 553, 480; package 9,300) as the before figures; no before run on ae6031ec5.

Rationale: The census writes a file on this machine, which a farm run cannot write back, so --host local is the only host that yields it; the entry names its own census as the before figures, so a second checkout and run buys nothing.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
