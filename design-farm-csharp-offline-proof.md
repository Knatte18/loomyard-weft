# A tier2 farm run on lym-csharp restores offline and passes

`farm-csharp-offline-proof` · Note · enhancement, farm, dotnet

Depends on: [`farm-nuget-test-restore`](design-farm-nuget-test-restore.md)

## Seen (2026-12-04, farm-nuget-test-restore Code-Bouncer round 1, F3)

`farm-nuget-test-restore` changed which packages the hub sends a farm .NET run, so test projects restore offline.
Its proof, a tier2 `--host farm` run on lym-csharp that restores offline and passes, needs the fixed hub binary in production, which a run cannot provide.

## Idea

Once production carries the fix, run tier2 `--host farm` on lym-csharp.
Check that it restores offline, `Microsoft.TestPlatform.ObjectModel` 17.12.0 included, and passes as a local run does.
Record the run in a report, and fix whatever package the hub still leaves out.
