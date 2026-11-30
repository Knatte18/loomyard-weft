```yaml
lens: fix-proposal
outcome: reported
```

Task: I challenged the review proposals that were carried out as proposed (F2, and F4's rewording; F1 and F3 were changed from the proposal).

Findings fixed as proposed and challenged: F2, F4.

1. **LOW.** Changed text: `_lym/landing/summary.md`, "## Cause", the new paragraph for F4.
   - **Problem:** F4's proposal to keep the "Which earlier run was killed" sentence is wrong. That sentence still states as fact that a run was killed, which is the unsupported claim F4 raised. It also nearly repeats the sentence before it.
   - **Evidence:** the text now reads "The run that left the processes could not be identified from what the report kept. Which earlier run was killed is not recorded anywhere the report kept." The review's F4 says "nothing in the report shows a killed binary".

2. **LOW.** Changed text: F2's descendant marking, set against `_lym/landing/summary.md` "## Change": "an earlier run's process never exits on its own".
   - **Problem:** the earlier set now includes children that those processes fork, and such a child can be a short command that does exit by itself. The stated reason for skipping the grace wait therefore no longer holds for every member of the set. The skip itself is still right, because the wait only protects this run's processes.
   - **Evidence:** the new `forker` row's child is `sleep 60`, which exits on its own. The test's `longGrace` comment says "A wait on an earlier run's process lasts until that process exits by itself".

I found no case where F2's parent-chain mark wrongly excuses a process of this run:
- A process of this run could get an earlier parent only through a client request to an earlier server, or by being adopted by an earlier subreaper.
- The earlier server's socket file goes when its run directory is removed, so a new client cannot reach it.
- A subreaper adopts only its own descendants.
- If an earlier parent exits before a scan, its child counts as this run's and fails the package, as it did before the fix. The docs' "unbroken chain of found parents" wording covers this.

Tool calls: none.
