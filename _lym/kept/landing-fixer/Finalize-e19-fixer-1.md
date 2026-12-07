verdict: fixed

## Parent changes

## Fixes

- `47b50fb0a` updates the tmux session recordings under `internal/testkit/tmuxrec/testdata` to the status bar this branch pushes: the status-format calls read `@lym_slack_state`, `@lym_autonomy_state` and `@lym_sync_status` instead of running `#(...)` commands, and the three `set-option -gu` unsets of those commands are gone. The stale recordings left every replayed session start unanswered, failing `TestPRReview_Wait`, `TestPRReview_Session` and `TestPRReview_Call` in `internal/landingshed`, and the replays in `internal/testkit/tmuxrec` and `internal/loomcli`. The new call arguments match a fresh real-tmux recording of every scenario; the tier-2 gate over the three packages passes 3512 of 3512.
