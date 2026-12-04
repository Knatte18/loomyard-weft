# The gate reads NU1301 as a restore failure, not a shortage

`nu1301-not-shortage` · Task · bug, gate, dotnet · running · Code-Burler-Review

## Seen (2026-12-04, farm-dotnet-warm-tree measurement on lym-csharp)

A farm .NET run that failed with `NU1301` (api.nuget.org unreachable, "Resource temporarily unavailable") was read by the gate as a resource shortage and rerun locally.
The words match the shortage pattern, but the cause is an offline restore that misses a package, which a rerun cannot fix.

## Idea

The gate's shortage classifier recognises `NU1301` and other NuGet restore errors as a restore failure, not a shortage, and reports it as such without a rerun.
Add a row for `NU1301` with that text to the classifier's tests.
