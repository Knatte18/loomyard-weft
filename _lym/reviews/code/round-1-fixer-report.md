---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The child-process anchor sits in the Linux integration test file, since a tier0 file such as proc_test.go may not call exec.Command. The child is also bounded below and above by /proc/uptime, because a read of the process-group field passes the three proposed anchors. The anchors do not observe what Main reads, so Main now keeps its start time in a package variable that the test compares."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "No elapsed-time assertion, since pattern/PATTERN-test-speed.md bars comparing a measured time to a bound where an outcome tells the paths apart. With a grace past the sleeper's 60 s, a loop that waits on the earlier process loses the machine finding and the kill, which the output and exit assertions catch."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed kept sentence, which earlier run was killed is not recorded, still presupposes a kill and repeats the new sentence. The two are one sentence that leaves the kill open."
---

# Fixer report, code round 1

## What changed

- **F1** (`1a4775943`, `e25ae3b6e`): added `TestProcStartTicks_FollowsTheUptimeClock` in `tmuxkit_integration_linux_test.go`.
  `Main` now sets the package variable `runStart`, and the test compares it with the binary's own start time.
  The proposal's unverified slack question: no tick of slack is needed, and the test passed with exact bounds.
- **F2** (`1a4775943`): `markDescendantsOfEarlier` passes the earlier mark down the found parent chain.
  The machine finding now says "belongs to a process tree older than this test binary", since a marked child did not itself start before the binary.
  The package doc, the `afterRun`, `leftover` and `leftovers` comments, `PATTERN-test-isolation` and the change description state the rule.
- **F3** (`1a4775943`): `TestAfterRun_ProcessOfAnEarlierRun` is table-driven, with rows for an earlier process, its late child (F2) and the equal-tick boundary.
  The proposal's unverified point: the equal-tick row reuses one read of the start time, and it passed.
  Output lines are compared sorted, since the scan's order is not numeric.
- **F4** (change description only): the cause is stated as fitting the evidence, not as established.
- **Self-check follow-ups:** the change description's grace-wait reason and test list, and the grace-wait sentence of `PATTERN-test-isolation` (`1d9efe8e8`).
- **Comment line breaks** (`903e8ddc4`): the comment check found wrapped or over-long lines among those this round added.
  They are rewritten as one sentence per line, with no code change.

### Red checks

All through the tier 2 gate, each with the code restored afterwards.

- `TestAfterRun_ProcessOfAnEarlierRun/StartedInTheRunStartTick`: with `<` changed to `<=`, failed with code 0 and a machine finding.
- `TestAfterRun_ProcessOfAnEarlierRun/ChildForkedAfterTheRunStarted`: without the `markDescendantsOfEarlier` call, failed with the child's line missing.
- `TestAfterRun_ProcessOfAnEarlierRun/StartedBeforeTheRun`: with the loop breaking only on an empty leftover list, failed after 60 s with empty output and a cleanly exited process.
- `TestProcStartTicks_FollowsTheUptimeClock`: with `fields[2]` read in place of `fields[19]`, failed on the child's bounds.
- `TestProcStartTicks_FollowsTheUptimeClock`: with `Main` discarding the read, failed with a kept run start of 0.

The final tier 2 run of the package, after the comment line breaks, passed: 15 passed, 0 failed, 17 skipped as other tiers' tests.

## Self-check

- fix-code-correctness, LOW, `Main`'s own read is unpinned: fixed.
- fix-affected-set, LOW, `Main`'s own read is unpinned (same defect): fixed.
- fix-affected-set, LOW, duplicated cause sentence in the change description: fixed.
- fix-consistency, LOW, duplicated cause sentence (same defect): fixed.
- fix-consistency, LOW, `PATTERN-test-isolation` grace-wait sentence covers every process (reported as outside this fix's text): fixed.
- fix-proposal, LOW, the kept cause sentence still presupposes a kill (same defect as the duplicate): fixed.
- fix-proposal, LOW, "never exits on its own" no longer holds for a forked child: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
