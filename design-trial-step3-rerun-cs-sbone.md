# Rerun step 3 of the tenter trial on cs and sbone

`trial-step3-rerun-cs-sbone` · Note · research

Depends on: [`tenting-dotnet-e100cd-decisions`](design-tenting-dotnet-e100cd-decisions.md)

## Seen

`docs/research/area-trial-sandboxes-round-3.md`: step 3 of the tenter trial is red on `cs` and `sbone`,
and `shuttle.tenting` is off there for that reason; it is on in `lyt` only.
The findings behind step 3 are built, but for the tented `dotnet` build on `cs`.
That build is studied in `docs/research/tenting-dotnet-nuget-denied.md`, which has landed:
it found the worker-node pipe at `/tmp/MSBuild<pid>` and the NuGet reads as the two causes,
and the decisions on them wait in the board note `tenting-dotnet-e100cd-decisions`.

## Idea

Once the decisions in `tenting-dotnet-e100cd-decisions` are taken and any grant or fix they choose is built,
turn `shuttle.tenting` on in `cs` and `sbone` again
and rerun step 3 of the trial on both, one run each and at most one repeat.
If it passes, tenting stays on there; if not, it is turned off again and each new failure is its own note.
