# Gate tier runs get a low CPUWeight so the desktop wins the CPU across cgroups

`gate-runs-low-cpuweight-scope` · Task · enhancement, gate, process, reed · draft

Depends on: [`gate-disk-retention`](design-gate-disk-retention.md)

## Seen (2026-11-29)

`gate-run-hygiene` runs gate tier and build shells at nice 10, and its code review found (F1, accepted as unconverged by the arbiter) that this does not reach the operator's desktop:
a nice value orders processes only inside one cgroup, and the gate tree, Chrome, kwin and `xremap` sit in sibling scopes under a cpu-controlled `app.slice`, where only `cpu.weight` divides the CPU.
So the typing lag on Neve under gate load stays.
The fixer deferred the fix because a CPU-only scope would move an uncapped tier out of its pane scope's memory cap (`reed.pane_memory_max_mib`).

## Idea

Start each tier and build shell in its own `systemd-run --user --scope` with a low `CPUWeight` (such as 1, or `idle`) and the same `MemoryMax` as the pane scope it leaves, so the memory cap still holds;
keep the nice value as the fallback where no scope starter is found.
Agent sessions and lym daemons keep normal weight.
Check by hand under gate load that typing in Chrome no longer lags.
