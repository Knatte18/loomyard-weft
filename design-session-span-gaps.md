# Webster records no session span, and a resumed session's span starts at its resume

`session-span-gaps` · Note · bug, webster, shuttle

## What was seen

Two faults in how a session's expected length and span are recorded, both on `main` at `528af50ab`.
A review in the Opus 5.6 bench found them, and its judge confirmed them:

- The runner built in `internal/webstercli/wiring.go` sets no launch estimate and records no span,
  so webster's sessions are missing from what the estimates are made of.
- A resumed session's span starts at its resume, since `internal/shuttleengine/run.go` stamps `CreatedAt` anew.
  The span then leaves out the time before the resume, and the estimate comes out too short.

## Idea

Give webster's runner the same launch estimate and span recording as the other runners.
Keep the first `CreatedAt` of a session when it is resumed.
