# gate test --host farm stays local for a shared_build tier with no notice

`farm-host-silent-local` · Task · bug, gate, farm · running · Code-Burler-Review

## Seen (2026-12-03, farm-dotnet-live-trial)

`lym gate test --tier 0 --host farm` in the lym-csharp hub ran on the caller's machine.
`farmRoute` in `internal/gatecli/farmroute.go` keeps every tier with `shared_build` off the farm, and `--host farm` does not override that.
The gate printed nothing to say the call stayed local, and the run records carry no host.

## Idea

Refuse `--host farm` on a tier the farm cannot take, naming the reason, or at least print that the run stays local and why.
Weigh whether a shared build could run on the farm for a .NET hub, whose tiers all share one build today.