# Research: tent grants from fixed system reads plus caches the tools name

`tent-grants-by-tool-query` · Task · research, shuttle · starting · Worktree-Create

## Question

How plausible is it to give every tented agent the same three kinds of access, for every language,
instead of grant lists written by hand per language:

1. read on the system directories, such as `/usr`, `/lib`, `/bin`, `/etc` and `/opt`, as one fixed rule;
2. write only in the worktree and the tent's private `/tmp` and private home, which tenter now builds per start;
3. read-only on each tool's package cache in the host home, at the path lym gets by asking the tool on the host before the tent starts,
   such as `dotnet nuget locals global-packages --list`, `go env GOMODCACHE` and `pip cache dir`,
   with packages missing from that cache downloaded into the tent's private home.

Landlock grants only, so nothing may grant the whole home directory: secrets such as `~/.ssh` and a `NuGet.Config` with feed credentials stay closed.

## What the report answers

- For C#, Go, Python and TypeScript, the languages lym's language table holds:
  the command that names the cache, whether its answer is stable and fast enough to run at every tent start,
  and whether the tool can read a read-only cache and write what is missing elsewhere,
  such as NuGet's `fallbackPackageFolders` or Go's `GOPROXY=file://` over the host's download cache.
- Every file in the host home a tool still reads outside its cache, such as `~/.gitconfig`, `~/.dotnet` or `~/.config/pip/pip.conf`,
  each with what it can hold of secrets and a proposal: a cleaned copy in the private home, or nothing.
- Which of the grants lym and tenter ship today the design would remove, and which it keeps, read from the code of both:
  lym's `internal/shuttleengine` and the tenter module lym pins.
- Whether the fixed system read on `/etc` opens anything a tent must not read, and what narrower rule would do.
- What breaks for an agent run under this design that works today, with the change each break needs.
- A verdict: plausible, plausible with named changes, or not, and the open questions a Discussion must settle.

## Bounds

- Read code and run read-only queries on Neve only: the cache commands above, `--version` calls and listings of the paths they name.
- Start no tent, no trial, no run and no farm call, and change no config, grant or code.
- One writer pass and the report as the run's only change, in `docs/research/`.
- The report is the input to a solid `motif` Discussion that looks for holes in it, filed after this task lands.
