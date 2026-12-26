# Check the caret before Enter at the folder-trust screen

`trust-screen-enter-unchecked` · Task · bug, claude, shuttle · starting · Worktree-Create

Depends on: [`ask-state-outlives-dialog`](design-ask-state-outlives-dialog.md)

## What was seen

On 2026-12-26 19:12 local a real session of Claude Code 2.1.358 quit at start with "Claude Code didn't start because this folder isn't trusted.", in `TestSmokeTurnsHookCapture` under tier3.
The last pane showed the caret still on the refusing option:

```text
Trust this folder?
❯ No, exit
  Yes, I trust this folder
enter to confirm · esc to cancel
```

The log is `_bolt/.lym/gate/runs/20261226T181214Z-tier3-2382271.log`.
The same test has passed against a real session, so the failure comes and goes.

## Cause

`TrustDismissSequence` in `internal/shuttleengine/claudeengine/startup.go` returns the caret moves and the Enter as one sequence,
and the startup poll in `internal/shuttleengine/wait.go` plays all of it from one capture.
Nothing reads the pane between the move and the Enter.
When the move is lost, the Enter confirms "No, exit" and the launch dies.
That the move was lost here is inferred from the last pane; no record shows the key.

## Idea

Press Enter only when a fresh capture shows the caret on the accepting option.
While it stands elsewhere, send only the moves and let the next poll read the pane again, inside the same startup deadline.
The gap between two dismissals must not hold the Enter back once the caret stands right.
The Codex engine's `TrustDismissSequence` in `internal/shuttleengine/codexengine/pane.go` gets the same rule if it can press Enter on a refusing option.

A test drives the startup poll with a pane that ignores the first move: no Enter goes while the caret is on "No, exit", and the session starts once a later move takes.
