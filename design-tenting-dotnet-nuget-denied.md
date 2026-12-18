# Find why dotnet restore and build fail inside a tent on the C# hub

`tenting-dotnet-nuget-denied` · Task · research, dotnet · starting · Worktree-Create

## Seen

Found in `docs/research/area-trial-sandboxes-round-3.md`.
On the C# sandbox hub `cs`, a tented drift capture failed with `The build failed` and no compiler error,
and the run gate build of the same solution failed with 0 errors after 10 minutes.
The hub orch read the cause as the shipped agent policy granting no `~/.nuget`; that is not proven.

## What to find

Establish why `dotnet restore` and `dotnet build` fail inside a tent on `cs` while they pass outside it.
Name the path, syscall or network reach the tent refuses, from the tent's own refusal records and the build's diagnostic output,
and show that granting it, and only it, lets restore and build pass.

## Caps

- One solution, the one the failed capture built on `cs`.
- At most two tented builds with diagnostic verbosity and one untented build to compare, and at most one repeat of each.
- The trial runs on `cs`, which is a sandbox hub of this hub; the run's agent drives it from its own pane.
- No change to the shipped agent policy, to the tenter module or to `cs`'s config.
  A grant tried for the proof lives only in a policy copy inside the run's own worktree and is removed after.
  When that copy needs `lym tenter approve`, the run asks the operator for it,
  and without the approval it reports the cause named from the refusal records alone.

## Report

The report lands under `docs/research/` as the run's commit.
It names the cause and proposes the smallest grant, or other fix, that cures it.
The operator decides whether that grant goes into the shipped policy; that change is a task of its own.
