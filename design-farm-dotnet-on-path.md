# The farm runs the Go tests that need dotnet on PATH

`farm-dotnet-on-path` · Task · enhancement, farm, dotnet · running · Code-Burler-Review

## Seen (2026-12-04, farm-only-test-failures whole tier runs on farm:septim)

Ten Go tests skip on the farm with "dotnet is not on PATH", while a local run on Neve runs them.
The skips name their cause, so nothing passes silently, but the farm proves less than a local run.

## Idea

Give the farm runner a .NET SDK on PATH, the same version the hub's local runs use, so these tests run on the farm.
Prove it with whole `--host farm` runs of the tiers that hold them, showing none of the ten skip.
