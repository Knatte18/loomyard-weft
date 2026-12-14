# Farm tier1 gate kills the cmd/lym test binary at the memory limit

`farm-tier1-cmd-lym-oom` · Task · bug, farm, gate, dotnet

Depends on: [`farm-two-machine-builds`](design-farm-two-machine-builds.md), [`gate-runs-view`](design-gate-runs-view.md), [`scoped-gates-miss-breaks`](design-scoped-gates-miss-breaks.md)

Imported from [issue #457](https://github.com/Knatte18/loomyard/issues/457).

**What happened.** "The tier1 gate on the farm twice killed the `cmd/lym` test binary at the 4096 MB memory limit while the C# fixture compile ran."
"The same tree passed with `--host local`."

**Why it is abnormal.** The same tree gets a different gate verdict by host, and the farm failure says nothing about the change under test.

**What to do.** Find why the `cmd/lym` tier1 binary exceeds the limit on the farm during the C# fixture compile, then raise the farm limit for it or bound the compile's memory.

Provenance: tent-git-host-runs/burler-code-r1.md
