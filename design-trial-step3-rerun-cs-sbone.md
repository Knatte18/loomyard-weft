# Rerun step 3 of the tenter trial on cs and sbone

`trial-step3-rerun-cs-sbone` · Task · research · running · Code-Burler-Review

## Seen

`docs/research/area-trial-sandboxes-round-3.md`: step 3 of the tenter trial is red on `cs` and `sbone`,
and `shuttle.tenting` is off there for that reason; it is on in `lyt` only.
The findings behind step 3 are built, but for the tented `dotnet` build on `cs`.
`docs/research/tenting-dotnet-nuget-denied.md` found two causes:
MSBuild's worker-node pipe at `/tmp/MSBuild<pid>`, and NuGet's reads.

## Decided

- Each tent gets a private mount namespace in tenter, with its own `/tmp` and its own scratch home for tool caches.
  No `/tmp` socket grant is shipped, and `-m:1` is not used.
- tenter's shipped agent policy grants read-only access to `~/.nuget/packages`, and never to the host's `~/.nuget/NuGet/NuGet.Config`;
  the scratch home carries its own `NuGet.Config`.
- NuGet's http-cache writes land in the scratch home, which settles the NU1900 audit warnings;
  no write grant and no `NuGetAudit=false`.

## Built

Landed task `tenter-bump-v0-12-0` (commit `ef2ddaa2b`) bumped the tenter module to v0.13.0:
each tent start has a private `/tmp` and home, and the lym agent policy grants `~/.nuget/packages` read-only.
The tenter release and the module bump this note waited for are done.
The policy is installed and approved on a host outside the repository, so each machine needs the new agent policy installed and approved before the rerun.

## Idea

Turn `shuttle.tenting` on in `cs` and `sbone` again
and rerun step 3 of the trial on both, one run each and at most one repeat.
On `cs` the run also proves a tented drift capture and a tented `dotnet test`, which no run has done.
If it passes, tenting stays on there; if not, it is turned off again and each new failure is its own note.
