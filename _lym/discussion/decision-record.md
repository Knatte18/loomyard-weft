## Goal

```markdown
## Seen

Twice on 2026-12-15 Bolt held modified renders no commit carried, and a landing refused with "branch main is dirty against origin" until the orch committed them by hand.
Both hand commits carried only run status changes.
Writes through `boardCriticalSectionRollingBack` (`SetRunStatus`, `SetStatus`, in `internal/boardengine/board.go`) save, render to disk, and only spawn the board pusher;
they commit nothing. The pusher commits as "board sync" no sooner than its interval since its last attempt (1 to 5 minutes, `internal/runpusher/run.go`),
yields to a hub pause, and a failed spawn is dropped.
Every render rewrites the README timestamp and age columns, so the render files stay dirty until then.
A landing's done mark goes through `PullThenCommitWritten` (`internal/fabricengine/bolt.go`), whose pull refuses a dirty Bolt.

## Idea

Every board write commits the paths it rendered under its own write lock, as `writePushed` does through `CommitWritten`; the pusher only pushes.
Beside that, `PullThenCommitWritten` commits leftover render files under the lock it holds instead of refusing, which covers a crash between render and commit.
Bolt must never hold uncommitted renders a later write trips on (operator, 2026-12-15).
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-916164 -->
- Ruled by arbiter on 2026-12-15, on finding F1, at round 1 at Code-Bouncer of run board-render-commits-at-write: Keep the departure: PusherSync keeps commitDirty. Every board write now commits its own renders under the write lock, so the pusher stays only the committer for Bolt writers outside the board write section (heddle, stencil seed, hub reconcile, tender), and dropping it would leave their files uncommitted.
<!-- /lym:ruling arbiter-r1-916164 -->
