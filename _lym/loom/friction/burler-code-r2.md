# Fixing code review round 2 of the farm throttle

The branch's tmux recordings were stale since it added the farm field to the status bar, and `lym gate test --guards ./internal/gatecli` passed over it.
It showed only when a docs-only fix ran `--guards` with no target, which took its scope from the whole branch diff and failed in `internal/landingshed` and `internal/testkit/tmuxrec`.
Earlier fix commits gated on the packages they changed never reach those tests.
