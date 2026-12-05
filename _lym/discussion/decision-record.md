## Goal

```markdown
Imported from [issue #357](https://github.com/Knatte18/loomyard/issues/357).

## Seen

Tier runs on OSL-1046 pay about 3 ms per process start that Neve does not (`tools/machinecost` and the measurements in the interim findings to IT),
and the machine's kernel runs eBPF programs on exec, open and mmap that Neve's does not.
Landlock adds a check on every file access of a restricted process: the kernel walks the rules of the domain on each path lookup,
and a nested role domain would add a second walk.
The Landlock research measured whether the rules work, not what they cost, and a test run opens and starts thousands of files and processes.
Stage 1 of the area landed (`area-seccomp-core`, `b0f0b3fdc`), with its ruleset in `internal/areaengine`; its cost is unmeasured.
Neve runs kernel 7.3.0-1007-oem with Landlock ABI 11, so this machine's half can run now.

## Operator decision (2026-12-05)

Run the Neve half now; the OSL-1046 half waits on that machine's kernel and is not part of this task.

## Work

- Add a `--landlock` mode to `tools/machinecost` that applies the area's real ruleset from `internal/areaengine` to the tool's own process,
  then runs the same process-start, file-operation and git workloads, so one report shows the unrestricted and restricted figures side by side.
- Run cap: on this machine only, 2 modes (unrestricted and `--landlock`) × 3 repeats each of the tool's standard workloads, no other runs.
- Record the result beside `gate-test-xdr.md` under `docs/benchmarks/`, stating the machine, kernel and Landlock ABI.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): The writer runs the 2x3 probes itself, and the report goes under docs/research

Decision: The writer runs the six probes itself in the foreground from its worktree root, as it proposed: build tools/machinecost to a binary in the worktree outside .scratch, alternate plain and -landlock, default counts, -dir and -out under the worktree, lym from PATH. Remove the built binary and the -landlock area temp root under /tmp afterwards, each by its literal path. The report goes under docs/research/ with the research index preamble, as the research instructions say, not under docs/benchmarks/; it names the machine, kernel and Landlock ABI, and links docs/benchmarks/gate-test-xdr.md for the OSL comparison.

Rationale: A research task's writer runs its own capped measurement; the research report location follows the research profile's own rule.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - report-finding1-per-lookup-cost (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
