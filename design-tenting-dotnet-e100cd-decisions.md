# Decide how a tented .NET build gets its worker-node pipe and NuGet reads

`tenting-dotnet-e100cd-decisions` · Note · feature

Depends on: [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md)

Report: `docs/research/tenting-dotnet-nuget-denied.md`.

A tented `dotnet build` on `cs` fails for two causes, one behind the other:
MSBuild's worker nodes bind their pipe at `/tmp/MSBuild<pid>` (whatever `TMPDIR` says), which the shipped agent policy does not grant,
so every node dies and the build ends after 10 minutes with 0 errors;
behind that, NuGet cannot read `~/.nuget/NuGet/NuGet.Config`.
A `/tmp` `[socket]` grant plus `[read]` on `~/.nuget/NuGet/NuGet.Config` and `~/.nuget/packages` let restore and build pass.

Findings that ask for a decision:

- **How to cure the worker-node pipe.** A `socket` grant on `/tmp` cures it, but it reaches `/tmp/tmux-1000`,
  so a tented program could replace a tmux server's socket; the report advises against shipping it.
  The choices: a private `/tmp` per start in tenter, `-m:1` in .NET hubs' build and tier commands (not tried),
  or the grant despite the risk.
- **Whether the shipped agent policy grants read on `~/.nuget/NuGet/NuGet.Config` and `~/.nuget/packages`.**
  They hold while every package is already in the host cache; a `NuGet.Config` with feed credentials would hand them to the tent.
- **What to do about the NU1900 audit warnings** (no write on `~/.local/share/NuGet/http-cache`):
  leave them, grant the write, or set `NuGetAudit=false` in .NET hubs.
- **Whether to prove the tented drift capture and `dotnet test`** once a fix lands; neither was run tented.
