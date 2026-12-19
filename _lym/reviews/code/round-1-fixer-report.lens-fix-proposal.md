```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (fix-proposal lens).

no findings

- **F1:** I built no case where the proposal is wrong. Putting a directory at the record path fails the real read, and the parent's run with that branch broken showed the row failing. In the rig, the empty peer link reads as no meetings.
- **F2:** The reworded sentence matches `SendReady`'s two routes and its orch-only refusal.
- **F3:** The `internal/creelcli` tests do hold the link-route clause.
- **F4:** The new usage text is true. `verbs.go:202`, `crosshub.go:90` and `crossmachine.go:142` set `ExpectReply` when the post waits.

Tool calls:
- `grep` over `cli.go` and the `creelengine` posting files: whether `--wait-reply` marks the message as expecting a reply was not in my context.
- `grep` for where `ExpectReply` is set across `internal/creelengine`: the first search showed only the cross-machine path, not the local or cross-hub ones.

No throwaway repository created.
