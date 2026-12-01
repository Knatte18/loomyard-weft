# Memory guard over-limit kill line does not say which processes held the memory

`memory-guard-kill-no-holders` · Note · bug, gate

Imported from [issue #347](https://github.com/Knatte18/loomyard/issues/347).

**What happened:** twice in one run a memory guard kill took several gate runs to place.

- A test that started 1100 `sleep` processes held 5.8 to 8 GB unless a process cap killed them between two memory samples.
  It failed the guard intermittently. The test came from an earlier batch, and the kill first showed up listing a later agent's new tests among the unfinished ones.
- A test binary whose tests start real servers and Go builds hit the guard twice while rows were moved onto a real server, before the rows fit.
  The guard counts every one of those subprocesses against the one test binary.

**Why it is abnormal:** the kill line (`internal/gaterun/memoryguard.go`) names the binary, its package, its `-test.run` filter and the total held, and says to "find the test that holds memory without bound".
It does not say which processes held the memory, so it gives no lead when the memory is in subprocesses, and the unfinished tests it points at need not include the cause.
A slice-pressure kill already names its largest holders; an over-limit kill does not.

**What to do:** in an over-limit kill, print the tree's split between the binary and its descendants, with the largest holders by executable name and the process count.
Say in the line that subprocesses count toward the limit.

Provenance: task slug `farm-tier-run`, notes `weaver-07-farmserve-runs-a1.md`, `burler-code-r2.md`.
