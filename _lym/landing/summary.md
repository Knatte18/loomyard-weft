# tmuxrec: remove the unused session-ends recording

No test outside `internal/testkit/tmuxrec` plays the `session-ends` recording any more,
so this removes its scenario and `testdata/session-ends.json`.

The scenario was the only one that ended a pane's process.
The `world` type, which carried the hook and the wait for that, and `paneEndPolls` and `paneEndPoll` go with it,
and each scenario now takes the `*tmuxrec.Session` directly.

## To run by hand

`TestRecordings_RealTmux` in `internal/testkit/tmuxrec` is edited here and was not run.
It drives the remaining scenarios over a real tmux, and is skipped unless tier 2 is selected:

```sh
LYM_TEST_TIER=2 go test -run '^TestRecordings_RealTmux$' ./internal/testkit/tmuxrec
```

## Merge danger

**Door:** two-way
**Blast radius:** tmuxrec
