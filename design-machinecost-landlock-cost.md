# machinecost: measure the cost of a Landlock ruleset per process start and file access

`machinecost-landlock-cost` · Note · enhancement, tools

Imported from [issue #357](https://github.com/Knatte18/loomyard/issues/357).

## Seen

Tier runs on OSL-1046 pay about 3 ms per process start that Neve does not (`tools/machinecost` and the measurements in the interim findings to IT), and the machine's kernel runs eBPF programs on exec, open and mmap that Neve's does not.
Landlock adds a check on every file access of a restricted process: the kernel walks the rules of the domain on each path lookup, and a nested role domain (the per-role rulesets of issue #355, not built) adds a second walk.
The Landlock research measured whether the rules work, not what they cost, and a test run opens and starts thousands of files and processes.

## State (2026-12-04)

Stage 1 of the area landed (`area-seccomp-core`, `b0f0b3fdc`), with its ruleset in `internal/areaengine`; its cost is still unmeasured.
The area refuses below Landlock ABI 9: Neve's kernel reports ABI 8, and OSL-1046 is not expected to get an ABI 9 kernel soon.

## Idea

- Add a `--landlock` mode to `tools/machinecost` that applies the area's real ruleset to the tool's own process, then runs the same process-start, file-operation and git workloads, so one report shows the unrestricted and restricted figures side by side.
- Run it on both machines, as the report compares them anyway, so the cost of the area on a machine with endpoint security is a measured number.
- Record the result beside `gate-test-xdr.md` under `docs/benchmarks/`.
