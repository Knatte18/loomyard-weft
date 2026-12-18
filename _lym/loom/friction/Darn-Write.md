# Building the costkit subreaper and measuring its spread

The first reaper design, which reaped exited children that no pidfd of the binary named, passed costkit's own test on the farm.
It then broke a reedengine test in the second measurement call: `os.FindProcess` opens a pidfd, so a polled orphan read as an os/exec child.
That cost a redesign and a second measurement allowance from the parent.

Diagnosing the redesign took a long chain of single gate calls with temporary debug logging.
This machine's `head -c` moves bytes without plain read and write calls, so `rchar` never counted the test orphan's copy,
which looked like the reaped orphan's usage never reached the subreaper.
Separately, `lym gate test --tier tier2` was refused (it wants `--tier 2`), and a repeat call carried the earlier pass until `--no-carry` was added.
