## Goal

```markdown
Lets `lym gate test` select one test of any tier, an `[Explicit]` test included,
and makes its failure and memory-kill lines show every finding and the processes that held the memory.

## gate test: tier 2 is hard-wired as the tmux tier, so a non-Go hub's run agent cannot run one test of its own tier 2

Imported from [issue #326](https://github.com/Knatte18/loomyard/issues/326).

Seen: in a .NET hub (DrillOpPlan) whose tier2 is a dotnet test tier for Models adapter tests, a darn writer called lym gate test --tier 2 -- --filter 'FullyQualifiedName~HookloadDetectionMeasurement'. gatecli/run.go refuses it: 'a run agent's call of tier2, the tmux tier, names no package', because gateslot.TmuxTier is the constant 2. Naming the test project as a target is then refused too: 'no command of tier2 holds {targets} or {test_targets}', since a dotnet tier names its project in the command. So a run agent has no form that runs one test of tier 2 in such a hub. Workaround: the orch ran the call itself from a fork (not a run agent) in the task worktree and passed the output to the writer by creel. Expected: the tmux tier comes from the hub's gate config (or only applies where a tier actually holds tmux tests), so a hub without tmux tests lets a run agent filter its tier 2 like any other tier.

## lym gate test: [Explicit] test cannot be selected under a tier filter

Imported from [issue #332](https://github.com/Knatte18/loomyard/issues/332).

A measurement class marked `[Explicit]` is skipped when run through `lym gate test --tier tier2`.
The tier's own `TestCategory` filter is ANDed with the name filter, so NUnit does not treat the run as selecting the explicit class alone.
The first gate run reported that no test ran; the measurement ran only after the agent dropped `[Explicit]` from the class.

This is abnormal because the repository's pattern for a measurement harness is an `[Explicit]` class, and the gate gives no way to run one: the run silently selects nothing.
Suggested fix: let `lym gate test` run a name-filtered explicit test without the tier's category filter, or report that the filter excluded an explicit test instead of a bare "no test ran".

Provenance: task bound-downward-stand-loops, note Darn-Write.md.

## gate: failure report cuts the findings list at seven lines

### Seen

A gate run failed, and its failure report cut the list of findings at seven lines (issue #338).
The remaining findings (broken links) showed only after a second gate run.
An agent fixes what the report shows, so a cut list costs one extra gate run per hidden batch of findings.
(task `fabric-core-add-clone`, notes `03-fabric-test-imports.md`)

Checked on main (2026-12-01): no cap of seven lines exists in `internal/gatecli` or `internal/gaterun`.
`failureReportLines` caps a whole report at 80 lines and its closing line counts what was cut.
`failureLines` (`internal/gatecli/counters.go`) keeps only the first eight lines of one failure, with no marker that lines were dropped.
That per-failure cap is the likely source: a single failing test that prints a list of findings loses the tail silently.
Not confirmed against the reported run.

### Idea

Print every finding, or state how many were cut and name where the full list is, for the per-failure cap too.

## Memory guard over-limit kill line does not say which processes held the memory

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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-danger-door-should-be-one-way (class consistency, severity MEDIUM, open in rounds 1)
  - trx-reader-kept-dropped-lines-untested (class design, severity MEDIUM, open in rounds 1)
  - verify-tail-keeps-end-and-hidden-lines-marker (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
