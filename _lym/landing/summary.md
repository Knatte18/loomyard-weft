# Fold tenting's hub tests into one flow that builds the hub once

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/tenting` among the costliest Go test packages by the processes and git calls its tests start.
Nearly all of that cost came from `agentpolicy_hub_linux_test.go`.
Five tests in it each built their own hub, task pair, sibling pair and approved tenter, then started a tented session under the shipped agent policy.
They now run as the ordered steps of one test, `TestAgentPolicy_ATaskSessionInAHub`, which builds the hub, both pairs and the session once.
Every assertion the five tests made is kept as a step.
Only test files change.

| `internal/tenting` | Before | After |
|---|---|---|
| Processes | 275 | 133 |
| Git calls | 268 | 131 |
| Top-level tests | 29 | 25 |

Before is the package's recorded cost for its full test run.
After is one full run of the package's tests on the branch tip, on a machine whose kernel lacks the Landlock ABI.
On that machine the flow skips after it has built its hub, pairs and tenter, just as each of the five tests skipped at the same point before.
On this machine the flow alone, run in full, started 138 processes and 136 git calls.

## Design decisions

- The steps share the session, so a failed step ends the test.
  The step that checks code nested in the session sets the tent mark and `TMPDIR` for itself alone,
  and the step that writes `~/.bashrc` runs last.
- The hub names the go language row before the session starts, for every step.
  Only the nested-code step needed it, since it checks the build cache the row places in the hub's agent cache.
  The steps that check read and write scope probe only named paths, which the row's settings do not touch.
- The read and write scope check and the check that the session writes its own index but no ref of either store are one step,
  `ReadsTheHubAndWritesItsWorktreeAndIndexAlone`.
  As a result, the five tests become one test with four steps, so the package's count of tests and subtests does not rise.
- The package's other tests build no hub, pair or repository per test, so they are unchanged.

## To check by hand

- The flow runs to its end only on a kernel with the Landlock ABI that tenter needs.
  It passed in full on this machine.

## Merge danger

**Door:** two-way
**Blast radius:** tests
