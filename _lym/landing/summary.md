# Report why dotnet restore and build fail inside a tent on the C# hub

Adds `docs/research/tenting-dotnet-nuget-denied.md` and lists it in `docs/research/README.md`, under platform.
The report finds why a tented `dotnet build` on the C# sandbox hub `cs` failed with 0 errors after 10 minutes,
and why the tented drift capture failed with `The build failed`.

## Findings

- **Cause 1, the one that failed the build:** each MSBuild worker node binds its named-pipe socket at `/tmp/MSBuild<pid>`.
  MSBuild uses that path whatever `TMPDIR` says, and the shipped agent policy grants nothing on `/tmp`.
  MSBuild's communication trace shows 110 nodes in 10 minutes, each dying in `Socket.Bind` with exit 134.
  The parent waits 30 s on each node and logs no error.
  Restore never started.
  The proxy events file holds no network reach for these builds, nor for the earlier failed runs on `cs`.
- **Cause 2, behind the first:** with a `/tmp` `[socket]` grant the nodes start, and restore fails in 4 s.
  It cannot read `~/.nuget/NuGet/NuGet.Config`, and logs one error per project.
- **Proof:** a policy copy with that grant plus `[read]` on `~/.nuget/NuGet/NuGet.Config` and `~/.nuget/packages`, and nothing else,
  builds the solution in 25 s with 0 errors.
  Six NU1900 warnings remain, because the vulnerability-audit cache is not writable.
- **Proposal:** ship the two NuGet read grants.
  Do not ship the `/tmp` grant as it stands: Landlock carries it to `/tmp/tmux-1000`, the user's tmux socket directory.
  Instead, give each start a private `/tmp`, or build with `-m:1`.
  Neither of those was tried.

## Design decisions

- **The trial runs:** five builds, within the study's caps.
  Each built a fresh `git archive` of `cs` at `93bbb45` with the dotnet build variables a verification build sets:
  - one untented build;
  - two tented builds under `cs`'s approved policy, the second with MSBuild's communication trace on;
  - two tented builds under a policy copy whose added grants the operator approved.
  The study's author ran them from their own shell, and the operator's delegate gave leave to do so.
  The copy and the archives were removed after the runs, and neither is committed.
- **How the tent was started:** the tented builds started tenter by hand, each placeholder given its value.
  So the host's own start check did not run, and the report says so.
- **A follow-up note** names the report and its findings that ask for a decision.
  It waits on this change.

## Merge danger

**Door:** two-way
**Blast radius:** docs
