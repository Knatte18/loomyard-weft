# Tackler cannot judge a stop at a detached chain commit

`tackler-detached-chain-head` · Note · bug, landing, shed

Imported from [issue #560](https://github.com/Knatte18/loomyard/issues/560).

Seen on lym build `eee484f0cee9`, in a .NET hub, on 2026-12-25.

## What was seen

Four task runs stood in one landing chain.
The first run's task worktree was checked out, detached, at the chain commit.
Afterwards Finalize halted the run, because the worktree could not be put back on its branch:

```
the task worktree could not be put back on its branch from the chain commit <sha>:
fabricengine: <task worktree> has uncommitted changes, so nothing is checked out: <five packages.lock.json files>
```

The first run turned on NuGet lock files and central package management.
The other three each add a `PackageReference` with an inline `Version`, and their commits hold no matching lock file change.
All five dirty files were tracked `packages.lock.json` files, written while the chain commit was checked out.
The likely writer is the `dotnet restore` of the chain's gate; its log was not read.
The run's own work was committed and pushed, so nothing of it was at risk.

The tackler could not judge the stop either:

```
tackler: the worktree snapshot: gitrepo: HEAD is detached at <sha>, not on a branch
```

So the stop went to the orch, and a run with sound work was reported as blocked.

## Workaround

Run `git restore` on the listed files in the task worktree, then `lym loom resume`.
The run was put back on its branch and a Go driver was spawned.

## Expected

After a chain check, lym discards what the check itself wrote to tracked files, since the worktree was clean before it,
and puts the worktree back on its branch.
A chain whose gate fails then falls back as for any other red chain.
The tackler should also be able to judge a stop whose HEAD is detached at a chain commit.
