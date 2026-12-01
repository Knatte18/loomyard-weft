# machinecost: measure the cost of a Landlock ruleset per process start and file access

`machinecost-landlock-cost` · Note · enhancement, tools

Imported from [issue #357](https://github.com/Knatte18/loomyard/issues/357).

## Seen

Tier runs on OSL-1046 pay about 3 ms per process start that Neve does not (`tools/machinecost` and the measurements in the interim findings to IT), and the machine's kernel runs eBPF programs on exec, open and mmap that Neve's does not.
Landlock adds a check on every file access of a restricted process: the kernel walks the rules of the domain on each path lookup, and a nested role domain (see the per-role rules note) adds a second walk.
The Landlock research measured whether the rules work, not what they cost, and a test run opens and starts thousands of files and processes (one fabricengine test starts about 2460).

## Idea

- Add a `--landlock` mode to `tools/machinecost` that applies the area's real ruleset to the tool's own process, then runs the same process-start, file-operation and git workloads, so one report shows the unrestricted and restricted figures side by side.
- Run it on both machines, as the report compares them anyway, so the cost of the area on a machine with endpoint security is a measured number before the area is built.
- Record the result beside `gate-test-xdr.md` under `docs/benchmarks/`.
