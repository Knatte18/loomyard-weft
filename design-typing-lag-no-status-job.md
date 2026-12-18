# TestTypingLag fails: reed status-format lines hold no #() job

`typing-lag-no-status-job` · Task · bug, reed, testkit · draft

Depends on: [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md), [`batten-fabric-test-restructure`](design-batten-fabric-test-restructure.md), [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md)

## Seen

`TestTypingLag` (`docs/research/reed/typing-lag`) failed at every `-p` setting of the Neve tier2 bench
(`docs/research/neve-gate-parallelism-bench.md`):
the reed server's status-format lines hold no `#()` job, which the test expects.
The finalize gate key skips the test, so the failure shows on no landing.

## Idea

Decide from the code whether the status bar dropping its `#()` job is intended.
If it is, rewrite the test to measure typing lag against the status bar as it is now.
If it is not, restore the job.
Then remove the test from the finalize key's skip list, so it guards again.
