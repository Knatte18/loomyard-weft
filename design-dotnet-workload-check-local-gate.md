# Local .NET gates leave on the workload check tied to the CLR crash

`dotnet-workload-check-local-gate` · Note · bug, gate, dotnet, process

## What was seen

In the C# farm trial (`docs/research/csharp-farm-trial.md`, fault 3) `dotnet test --no-build` in a gate on Neve ended with `Internal CLR error. (0x80131506)`, exit 134. The gate's one rerun passed.
`docs/research/dotnet-clr-crash-cause.md` names the SDK's background workload update check as the likely cause.

- The farm's .NET row sets `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=true` (`internal/langtable/languages.yaml`).
- A gate on the hub's machine gets only the switches of `BuildServerOffEnv` (`internal/proc/buildserver.go`).

That the check caused this crash is not shown: a gate on Neve writes no crash report.

## Idea

Set the same switch for every .NET build and tier a gate runs on the hub's machine.
