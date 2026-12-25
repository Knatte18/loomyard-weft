# Each NuGet restore on the farm spends about 6 s on an audit it cannot make

`farm-nuget-audit-offline` · Task · bug, farm, dotnet · draft

## What was seen

In the C# farm trial (`docs/research/csharp-farm-trial.md`, fault 4) every restore on Septim took 5.7 to 6.9 s for a project with packages, against 0.2 to 0.4 s on Neve, and gave two `NU1900` warnings per such project.
The audit is the likely cause; no run was made with it off.
A solution that treats warnings as errors would probably fail on the farm for this alone.

- The farm's .NET settings do not turn it off (`run_settings` of the dotnet row in `internal/langtable/languages.yaml`).

## Idea

Set `NuGetAudit=false` among those settings, since MSBuild reads an environment variable as a property. A project that sets the property itself still wins. Measure one restore before and after.
