# Turn off the dotnet SDK workload update check in farm and fixture runs

`dotnet-workload-notify-off` · Task · bug, farm, dotnet · running · Friction-Reflect

## What was seen

The study `docs/research/dotnet-clr-crash-cause.md` (f7f1b6378) found 27 `Internal CLR error. (0x80131506)` crashes of `dotnet` from 2026-12-06 to 2026-12-08,
25 in `dotnet` runs on the test farm, 2 on Neve.
All three that left a crash report had the SDK's background workload-update check running
(`WorkloadManifestUpdater.BackgroundUpdateAdvertisingManifestsAsync`) while the JIT compiled.
A farm run gets a fresh `HOME`, so the SDK runs that check on every command,
and the run's network is loopback only, so every NuGet lookup in it throws.

## Idea

- Set `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=1` in the environment of every farm .NET run,
  in `dotnetSDKToolchain.settings` (`internal/farmserve/dotnet.go`).
- Set it too in the environment the local .NET fixture tests hand `dotnet`, where the gate builds one.
- Update the study's `status` and `outcome` to name this change.
