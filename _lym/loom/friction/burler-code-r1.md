# Fixing code review round 1: board policy split

The first whole-diff gate run failed on two tests the findings did not touch.
`TestCLITree_EveryCommand` failed on the new `lym board policy` group, a defect of the reviewed change that the review did not report:
its verdict says the correctness lens ran every new branch and found none.
`TestStartCapture/an_unreadable_wait_record_keeps_a_queued_child_queued` in `internal/driftengine` failed once and passed on the later runs,
in a package the branch does not change, so it looks intermittent.
