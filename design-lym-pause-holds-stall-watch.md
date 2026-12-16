# A pause lym sets itself holds the stall watch off without end

`lym-pause-holds-stall-watch` · Note · bug, dobby, tender

Depends on: [`stall-watch-holes`](design-stall-watch-holes.md)

## Seen

The push check paused `autonomy-executors` on 2026-12-06 at 19:13 UTC.
Its writer stood 66 minutes, worked on under the pause once the operator typed into its pane, and stood 166 minutes more.
The watch recorded nothing.

## Cause

`tendercli.PausePair`, which the pre-push check in `internal/loomcli/prepush.go` calls, writes a plain pause with no reason.
Any pause that covers a run holds every stall and notice of it (`internal/dobbyengine/knockoff.go`, `runnotice.go`),
whether someone chose it or lym set it, and nothing speaks of a pause that stands.
The run notices also skip a run whose batten status is not running, so its child goes unread.

## Idea

- A pause lym sets itself carries its reason, and is a stall the watch chases when it stands.
- A hold the orch or the operator chose stays quiet.

Report: `docs/research/stall-watch-holes.md`, cause 2.
