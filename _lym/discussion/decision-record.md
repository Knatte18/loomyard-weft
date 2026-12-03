## Goal

```markdown
## Seen (2026-12-03)

`internal/beamcli` failed tier2 outside any test twice, with the same leak:
`tmuxkit: process <pid> left running by the package` for a `lym loom pusher --worktree ...` process
started under `TestDobby_ReexecsOntoAReplacedBinary`'s temp dirs, its `_bolt` already deleted.
Gate logs `_bolt/.lym/gate/runs/20261202T211233Z-tier2-1680637.log` and `20261203T070412Z-tier2-463471.log`;
the second spent `status-line-row-kind`'s last Finalize attempt, though that run touches no beamcli code.

## Idea

The test, or the dobby re-exec path it drives, starts a pair's pusher that outlives the test.
Make the test stop every pusher it starts, or keep the re-exec path from starting one under test, before the package's leak check runs.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
