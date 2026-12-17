# Rerun step 3 of the tenter trial on cs and sbone

`trial-step3-rerun-cs-sbone` · Note · research

Depends on: [`tenting-dotnet-nuget-denied`](design-tenting-dotnet-nuget-denied.md)

## Seen

`docs/research/area-trial-sandboxes-round-3.md`: step 3 of the tenter trial is red on `cs` and `sbone`,
and `shuttle.tenting` is off there for that reason; it is on in `lyt` only.
The findings behind step 3 are built, but for the tented `dotnet` build on `cs`, which `tenting-dotnet-nuget-denied` studies.

## Idea

Once that study lands and any grant it proposes is decided, turn `shuttle.tenting` on in `cs` and `sbone` again
and rerun step 3 of the trial on both, one run each and at most one repeat.
If it passes, tenting stays on there; if not, it is turned off again and each new failure is its own note.
