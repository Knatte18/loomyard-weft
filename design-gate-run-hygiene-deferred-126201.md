# gate-run-hygiene: BLOCKING findings deferred at Code-Bouncer round 1

`gate-run-hygiene-deferred-126201` · Note · bug

Run gate-run-hygiene accepted round 1 at Code-Bouncer past its spent review budget with BLOCKING findings open.
The round's fixer deferred them, and the task's scope was closed, so they are filed here for a new task.

Open BLOCKING ledger entries: nice-does-not-cross-cgroups.

Deferred findings:

- F1: A per-process nice of 10 does not let interactive programs win the CPU over a gate run, because the gate tree, Chrome and xremap sit in sibling cgroups under a cpu-controlled app.slice, where only cpu.weight divides the CPU between them. Deferred because: The premise holds: a nice value orders processes only within one cgroup. The proposed CPU-only scope would move an uncapped tier out of the pane scope and so out of its memory cap (memory.max 8589934592 on this host, set by reed.pane_memory_max_mib), and no tier of this hub sets memory_mb. Choosing between that, a low CPUWeight on every strand pane scope, or accepting the bound is a tradeoff for the parent. Only the false claims were corrected.
