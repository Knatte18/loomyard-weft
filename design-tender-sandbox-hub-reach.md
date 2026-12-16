# Let a run pause and resume runs on its sandbox hubs

`tender-sandbox-hub-reach` · Task · enhancement, tender · running · Code-Burler-Review

## Seen

A driver run on loomyard's hub drives trials on the sandbox hubs `lyt`, `cs` and `sbone`.
Its steps pause and resume runs there, and `lym tender` refuses it:
`refuseCaller` in `internal/tendercli/cli.go` lets an agent pause, resume or revive only its own pair.
The writer then asks loomyard's orch to run each pause and resume for it,
as in `docs/research/area-trial-lyt-steps-4-7.md` and again in the third sandbox trial.

## Idea

Give `lym tender pause`, `resume` and `revive` the same sandbox permit
that hub-wide config writes and task creation already have through `internal/sandboxhub`:
a run session may act on any pair, or the whole hub, of a hub its own hub lists in `creel.sandbox_hubs`.
Its own hub stays as now, its own pair only.
The check stays a guard against a mistaken call, as `sandboxhub` states for the writes it permits.
