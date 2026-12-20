# Fold tenting's hub tests into one flow that builds the hub once

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/tenting` among the costliest Go test packages
by the processes and git calls its tests start.
In `agentpolicy_hub_linux_test.go`, five tests each built their own hub, pairs and approved tenter,
then started a tented session under the shipped agent policy.
They now run as the ordered steps of one test, `TestAgentPolicy_ATaskSessionInAHub`,
which builds the hub, a task pair, a sibling pair and the session once.
Every assertion the five tests made is kept in a step.
No production code changes; `pattern/PATTERN-tent-git-writes.md` now names the new test.

| `internal/tenting` | Before | After |
|---|---|---|
| Processes | 275 | 133 |
| Git calls | 268 | 131 |
| Top-level tests | 29 | 25 |

Before is the package's recorded baseline for its full test run.
After is one full run of the package's tests on the branch tip, sent to the build farm.
The farm machine's kernel lacks the Landlock ABI that the tenter needs,
so there the new test skips after it has built its hub, pairs and tenter.
The After counts therefore may leave out what the steps themselves start,
and the baseline does not say on which machine its counts were taken.
The two columns may not measure the same case, so the size of the drop is not established.

## Design decisions

- The steps share the session, so a failed step ends the test.
  The step that checks code nested in the session sets the tent mark and `TMPDIR` for itself alone,
  and the step that writes `~/.bashrc` runs last.
- The hub names the go language row before the session starts, for every step.
  Only the nested-code step needs it, since it checks the build cache the row places in the hub's agent cache.
- The read and write scope check and the check that the session writes its own index but no ref of either store
  are one step, `ReadsTheHubAndWritesItsWorktreeAndIndexAlone`.
- The package's other tests build no hub or pair, so they are unchanged.

## To check by hand

- The new test runs to its end only on a kernel with the Landlock ABI.
  It passed on such a machine; a run that skips it covers none of its steps.
- Test names in `pattern/PATTERN-tent-git-writes.md`, the "Held by" list of "The grants":
  no automated check catches a deleted test named there, so confirm that each name it lists exists.
- The After column of the table: confirm its counts against a farm run of `internal/tenting` on the branch tip.
- The Before column of the table: find which machine its counts were taken on,
  and whether that run skipped the new test's steps or ran them.

## Merge danger

**Door:** two-way
**Blast radius:** tests
