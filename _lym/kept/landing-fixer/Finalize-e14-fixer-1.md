verdict: fixed

## Parent changes

## Fixes

- 287513c6f — `TestCLIForm_EveryCommand` failed on `lym area show`, whose Use `show [--task <worktree>]` named an optional flag; the Use is now `show`, and the Long help still describes `--task`. The test passes under tier 2.
