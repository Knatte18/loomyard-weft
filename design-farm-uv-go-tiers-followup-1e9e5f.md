# Set gate.farm.toolchains to send uv and node on the loomyard hub

`farm-uv-go-tiers-followup-1e9e5f` · Note · enhancement, gate

Task farm-uv-go-tiers documents that a Go hub whose tests run uv or node names python and typescript in gate.farm.toolchains, which sends the hub machine's uv with its CPython, and node and npm, to the farm.
The loomyard hub's key still lists only dotnet, so its tiers still find uv and node on septim only through the operator's hand install of 2026-12-07.
The key is hub-wide config that no run agent may write: apply `lym config gate --set farm.toolchains=[dotnet,python,typescript]` from the prime worktree, then run `lym gate farm pair`, and check that a tier including internal/gatecli no longer skips TestVitestJUnitContract on the farm,
and that a landing gate (parent-align or finalize) no longer skips TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, which runs only at landing since it carries `//lym:only parent-align finalize`.
The prime needs a uv-managed CPython for the python entry, such as `uv python install` makes.

The arbiter of run farm-uv-go-tiers left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept the gap: the documented route, where a hub whose tests run uv or node names python and typescript in gate.farm.toolchains, is this run's deliverable for the entry's first idea; no code or config change is asked of the fixer.
