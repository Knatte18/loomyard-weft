# Decide how a tented .NET build gets its worker-node pipe and NuGet reads

`tenting-dotnet-e100cd-decisions` · Note · feature

Depends on: `ten:private-tmp-and-scratch-home`

Report: `docs/research/tenting-dotnet-nuget-denied.md`.

A tented `dotnet build` on `cs` fails for two causes, one behind the other:
MSBuild's worker nodes bind their pipe at `/tmp/MSBuild<pid>` (whatever `TMPDIR` says), which the shipped agent policy does not grant,
so every node dies and the build ends after 10 minutes with 0 errors;
behind that, NuGet cannot read `~/.nuget/NuGet/NuGet.Config`.
A `/tmp` `[socket]` grant plus `[read]` on `~/.nuget/NuGet/NuGet.Config` and `~/.nuget/packages` let restore and build pass.

## Decided

- **The worker-node pipe** (operator, 2026-12-18): each tent gets a private mount namespace inside tenter,
  with its own `/tmp` and its own scratch home for tool caches.
  The `/tmp` socket grant, which reaches `/tmp/tmux-1000`, is not shipped, and `-m:1` is not used.
  The work is a task on the tenter hub; loomyard bumps the tenter module once it is released.

## Open

- **Whether the shipped agent policy grants read on `~/.nuget/NuGet/NuGet.Config` and `~/.nuget/packages`.**
  They hold while every package is already in the host cache; a `NuGet.Config` with feed credentials would hand them to the tent.
  A private scratch home may settle this case as well.
- **What to do about the NU1900 audit warnings** (no write on `~/.local/share/NuGet/http-cache`):
  leave them, grant the write, or set `NuGetAudit=false` in .NET hubs.
- **Whether to prove the tented drift capture and `dotnet test`** once a fix lands; neither was run tented.
