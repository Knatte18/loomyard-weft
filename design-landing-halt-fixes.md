# Finalize reruns a leaked-process failure and its spent-attempts halt names what happened

`landing-halt-fixes` · Task · bug, landing, gate

Depends on: [`prreview-real-github-test`](design-prreview-real-github-test.md)

Imported from [issue #370](https://github.com/Knatte18/loomyard/issues/370) and [issue #371](https://github.com/Knatte18/loomyard/issues/371).
Both came from one Finalize halt of task `status-line-row-kind`.

## Leaked-process failures get the same-head rerun

A Finalize landing gate ran 39918 tests with none failed and exited 1 on one package-level failure:
a `tmuxkit: process <pid> left running by the package` line for `internal/beamcli`, reported as `failed outside any test`.
The same-head rerun excludes every package that failed outside any test, on the ground that a rerun repeats it,
which holds for a build error and not for a leaked process.
A flaky leak therefore costs a fixer attempt, or halts the run when none is left.

Let the landing gate rerun a failure whose only package-level cause is a leaked process, running that package once more,
and record it as flaky when the rerun passes.
Build, vet and lint failures keep their present handling.

## The spent-attempts halt names what happened

In one Finalize step the fixer repaired a failing landing gate in two attempts (`end=fixed spent=2 cap=2`), and the fix review approved the range.
The parent branch then moved, Finalize merged it again, and the gate failed on a new, unrelated failure.
The run halted with `landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; ... fixer commits: <X>..<X>`,
both ends the head after the second parent merge.

- Leave the `fixer commits` clause out, or name the commits the fixer did make in this entry, when the range is empty.
- Say in the reason that the attempts were spent on an earlier, since repaired failure when that is the case.
- Decide whether an approved fixer range followed by a new parent merge should refill the attempts.
