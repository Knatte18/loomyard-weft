# gate test: tier 2 is hard-wired as the tmux tier, so a non-Go hub's run agent cannot run one test of its own tier 2

`gate-tier2-hardwired-tmux-tier` · Note · bug, gate, dotnet

Imported from [issue #326](https://github.com/Knatte18/loomyard/issues/326).

Seen: in a .NET hub (DrillOpPlan) whose tier2 is a dotnet test tier for Models adapter tests, a darn writer called lym gate test --tier 2 -- --filter 'FullyQualifiedName~HookloadDetectionMeasurement'. gatecli/run.go refuses it: 'a run agent's call of tier2, the tmux tier, names no package', because gateslot.TmuxTier is the constant 2. Naming the test project as a target is then refused too: 'no command of tier2 holds {targets} or {test_targets}', since a dotnet tier names its project in the command. So a run agent has no form that runs one test of tier 2 in such a hub. Workaround: the orch ran the call itself from a fork (not a run agent) in the task worktree and passed the output to the writer by creel. Expected: the tmux tier comes from the hub's gate config (or only applies where a tier actually holds tmux tests), so a hub without tmux tests lets a run agent filter its tier 2 like any other tier.