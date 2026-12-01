# Land deploys before the landed commit reaches origin

`land-pusher-skips-main` · Task · bug, landing, deploy

## Seen (2026-12-01)

`project-chain-settings` landed on the prime's `main` as 0e4f21e36 at 19:13 UTC, minutes after `farm-provisioning` (a2ca64192).
Its Land row's deploy refused: "HEAD 0e4f21e36 is not on origin/main; push it to main before deploying to production".
The pusher Land spawned had exited without pushing, and origin/main stayed at a2ca64192.
A rerun of the row failed the same way, and `lym fabric push` in the prime pushed the records side only,
answering "branch main has unpushed commits; the prime's code side is left for the operator to push".
The orch pushed `main` by hand and reran `lym batten run project-chain-settings`, which landed it.
The next landing, `plan-review-loop` (6bcf86f08) at 19:33 UTC, stalled the same way and was landed the same way.
Landings earlier the same day, up to `farm-provisioning` (a2ca64192), pushed `main` by themselves.
The first stalled landing ran on the build deployed from a2ca64192, so that change is the first suspect.

## Idea

Land makes sure the landed commit is on the parent's origin before it deploys:
it pushes the code side itself, or waits on the pusher and reads its outcome,
and a pusher that exits with the commit unpushed is reported with its cause rather than left to the deploy's refusal.
