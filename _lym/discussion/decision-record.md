## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a58208 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 1 at Code-Bouncer of run trial-step3-rerun-cs-sbone: Accept lyt with shuttle.tenting off until the write-probe fix in tent-probe-private-home lands. The note's account stands unchanged, and turning lyt on again is left to board note trial-step3-rer-1b9c97-decisions.
<!-- /lym:ruling arbiter-r1-a58208 -->
