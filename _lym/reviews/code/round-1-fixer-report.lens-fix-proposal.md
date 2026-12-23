```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out, looking for cases where a proposal is wrong or breaks something.

**LOW: F4, the new failing line in `runSkippedHere` (`internal/gatecli/farmskips.go`).**
Its way forward, "run their top-level tests here with --host local", does not clear the failure.
- **Case:** the farm skips `TestX/<name>`, and that subtest name does not exist on this machine.
- **What happens:** `--host local -- -run TestX` runs the parent and passes. The next run of the failed call goes to the farm again, skips the same subtest, runs `^TestX$/^<name>$` here, finds nothing, and fails the same way.
- **Why the local pass does not help:** the hand run's args differ from the failed call's, so it does not settle that call. A finalize call with no `--host` still places on the farm.
- **What would clear it:** the line has to say to give the subtest the same name on both machines, or to give the farm the capability.

**LOW: F8, the command added to "Check by hand" in `_lym/landing/summary.md`.**
It is `lym gate test --tier 2 ./docs/research/reed/typing-lag -- -run '^(TestTypingLag)$'`.
The study's own command (`docs/research/reed/typing-lag/report.md:60`) is `lym gate test --tier 2 --host local ./docs/research/reed/typing-lag -- -run '^TestTypingLag$' -v`.
Without `--host local` a hand run may be placed on the farm and measure the wrong machine.
Without `-v` the echo times the test logs for a passing run are not shown.

I found no breaking case for F1, F3, F5, F6, F7, F9 or F10.
I did not read the code of `lease.Run` in the farm library, so F6 rests on it sending the tree once per attempt.

Calls made:
1. A grep for where `tree.Write` is called, to see whether one attempt can send the worktree again after the local run has started (F6). `farmattempt.go` was not in context.
2. A read of the send closure in `farmattempt.go` and of the "The measurement" section of `report.md`, for F6 and the F8 command. Neither was in context.

I created no throwaway repository.
