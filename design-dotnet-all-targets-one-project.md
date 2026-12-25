# A whole run of a .NET tier whose all_targets names two projects fails with MSB1008

`dotnet-all-targets-one-project` · Task · bug, dotnet, gate · draft

Depends on: [`dotnet-gate-several-projects`](design-dotnet-gate-several-projects.md), [`farm-gate-unrestored-local`](design-farm-gate-unrestored-local.md)

A whole run puts every word of `gate.tiers.<tier>.all_targets` into one invocation (`scopeInvocations` in `internal/gatecli/tiers.go`), and `dotnet test` takes one project.
The example tier in `docs/dotnet-hub.md` names two projects there, so by the code its whole run fails with MSB1008. This was read from the code, not run.
Explicit targets run one invocation per project since `dotnet-gate-several-projects`.

Splitting the whole run the same way also needs the green record to change: `recordPass` and `subtract` in `internal/gatecli/green.go` take a pass as whole only when one invocation ran every word of `all_targets`.
The other way is to refuse several projects there and name a solution file in the guide.