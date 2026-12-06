# Fixing the round-1 code review of the loom speed-up change

Two things cost time.
My shell commands began with `cd` into the worktree I already work in, which moved the shell's directory twice, once to the gate runs directory, until I used `env -C` and `git -C` throughout.
The instructions for F8 point at a per-test time for each own-hub case the change removed, but no gate log or the remeasure report holds one for most of them, so I could name a measured cause for one check only and left the rest in the report's deferred section.
One Edit call named a path that does not exist and failed without touching anything.
