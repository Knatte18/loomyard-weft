## Goal

```markdown
## Why

The run loomcli-pair-beam-git-cut measured on 2026-12-19 that `TestFinalizeQueue_RunsLandOverOneHub` alone starts 1,174 git processes inside `landingshed.Finalize` and the fabric engine reads it calls.
One Finalize runs about 8 diffs (name-only and conflict), 7 merge-base checks, status, `fetch --prune` and merge-tree.
Many of them read the same commits again.

## Change

- Compute each Finalize's merge base, changed-path set and conflict check once and pass them down, rather than re-reading them per step.
- Serve the reads that remain through the in-process go-git reader in `internal/gitrepo`.
- Keep writes, merges and pushes as git processes.

## Done when

The git census of `internal/loomcli` tier1 falls by at least 1,000 processes from 5,058, with no test dropped.

## How to run it

Split the work by area and hand each to its own subagent.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-1fcd2a -->
- Ruled by parent on 2026-12-19, on finding F1: Accept the reachable fall, about 340 processes to 4,720 in internal/loomcli tier1, as the outcome and keep the change description's To check entry; the fixture-setup processes go to fixture-pair-add-cheap, which already owns them.
<!-- /lym:ruling parent-1fcd2a -->
