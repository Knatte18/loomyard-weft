# End the asking state when a permission dialog ends

`ask-state-outlives-dialog` · Task · bug, shuttle, claude · draft

Depends on: [`hub-languages-around-gate`](design-hub-languages-around-gate.md), [`risk-unmarked-outside-text`](design-risk-unmarked-outside-text.md)

## Seen

In the Snake trial (`snake-goal-trial`), 2026-12-26, a permission dialog in the agent of `snake-hidden-screen` ended at 16:45:29 UTC, denied by Claude Code after it timed out.
The agent worked on at once, but its session state read asking from 16:43:29 until its turn ended at 16:46:27.
A sender or a watcher then takes a working agent for one that waits on a person.

## Cause

The `PermissionRequest` hook makes an ask signal (`internal/shuttleengine/claudeengine/signals.go`), and nothing releases it when the call ends.
Only a turn start, a turn end or an interrupt does (`internal/shuttleengine/sessionstate.go`).

## Idea

Release the ask when the call it belongs to ends, allowed, denied or timed out, and when the agent makes its next call.
