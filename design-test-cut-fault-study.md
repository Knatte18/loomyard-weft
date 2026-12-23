# Measure what the cut test suites no longer catch, with small faults put in on purpose

`test-cut-fault-study` · Task · research, testkit · starting · Worktree-Create

## Question

The test cuts of project `test-cut` removed about 31,000 net test lines from the shed, webster and loom packages.
They were checked with lists of removed tests and by review; nobody has measured what the remaining tests no longer catch.
Put small faults into the production code and count how many the tests catch before and after each cut.

The answer decides whether the standard in the Sketch `landing-fabric-cut-redo` (D2) is safe to use for the next cut,
so this study lands before the parts of that Sketch start.

## Setup

| Group | Cut commit | Packages under `internal/` |
|---|---|---|
| shed | `1c56e8f40` | `shedadapters`, `loomshed`, `shedrecipe`, `shedengine`, `shedverbs`, `sheddriver` |
| webster | `302bda682` | `websterengine`, `webstercli`, and `webstercore`, which exists only after the cut |
| loom | `04c5428c0` | `loomcli`, `planparser`, `planglyph`, `loomrecipe`, `loomengine`, `burlerengine` |

"After" is the cut commit, and "before" is its first parent.
Use two bench pairs, one for each side, made as the bench rules say and moved from group to group.
Remove both at the end. No fault is ever committed.

## Faults

- 20 faults per group, 60 in all.
  In each group, 10 are critical: the break could lose work, land a change without its gate or review,
  push to the wrong place, remove something in use, or corrupt a record or run state.
  The other 10 are ordinary branches, refusals and values.
- Choose and write down all 20 of a group from the production code alone, before opening any of its tests or the cut's list of removed tests.
  Spread them over the group's packages by production size.
- A fault is one small change a person could plausibly make: a turned condition, a skipped check, a wrong operand, a dropped error, a missed step.
  It compiles and changes behaviour.
- Each fault must fit both sides.
  Where the cut moved a rule, put the same fault in the rule's place on each side.
  Replace a fault that has no counterpart, and say so.

## Runs

- One `lym gate test` call per fault and side, over the packages of the group that can reach the faulty code, at tier0 and tier1.
  Leave tier2 out and name the faults whose only guard could sit there.
- One call per group and side without a fault, first, to know which tests already fail there.
- A fault counts as caught only when a named test fails that passes without the fault.
  The exit code alone proves nothing, since a budget or baseline can also fail the call.
- For each critical fault caught before and missed after, one more call on the after side over the packages that import the faulty one,
  since a broad flow elsewhere may catch it.

Cap: 60 faults, one repeat, and at most 150 gate calls in all, counting reruns after a crash.
The study starts no LLM session of its own beyond the writer's, and no trial program.
The writer makes and undoes each fault by hand with the edit tool, and writes no script for it.
State the load during the calls; wait for no quiet machine.
The calls go to the farm, as the hub's gate setting says.

## Report

`docs/research/test-cut-fault-study.md`, with:

- a table per group: caught before, caught after, split into critical and ordinary;
- every fault caught before and missed after: the fault, the test that caught it, and whether that test was deleted, trimmed or rewritten;
- every critical fault missed on both sides, which is a gap older than the cut;
- for each lost critical fault, the row or assertion to add and the existing test it belongs in;
- a verdict on D2 of the Sketch: keep it, or the change it needs.

The study fixes nothing itself.
It says plainly what 20 faults per group cannot show: a difference of one or two is no finding.
