# A terminal stays on the empty shell window while its session has a live agent

`viewer-left-on-empty-shell` · Note · bug, reed, shuttle

## What was seen

Every reed session has a permanent shell window.
`lym shuttle run --focus=false` starts an agent in a window of its own and leaves the viewer on the empty shell.
When an agent's window closes, the viewer falls back to that shell too.

On 2026-12-22 the four bench pairs each opened a desktop terminal that showed only an empty shell while their agents worked.
The operator took the agents for not started.
`lym reed follow` on each session brought the agents into view.

## Idea

A terminal attached to a session does not stay on the empty shell window while the session has a live agent.
`--focus=false` keeps its purpose, which is not to pull the viewer away from another agent they are watching:
it moves the viewer only when they stand on the untouched shell window.
A viewer who typed in the shell stays there.
