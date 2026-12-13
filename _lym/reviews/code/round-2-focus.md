---
round: 2
focus:
  - "internal/runproc/end.go (`quitRecord`, `QuitRecord`) with the `EndRecord` that follows it in internal/runpusher/holder.go: when the stalled holder exits on SIGQUIT, or outlives the grace, are its process group and descendants (such as a hung git or ssh child) all ended, is any process signalled that should not be, and what do survivors report?"
  - "The claims about what `QuitRecord` and `EndRecord` end, in the doc comments of internal/runproc/end.go, internal/runproc/doc.go, the rule line, bullets and Enforcement list of pattern/PATTERN-child-processes.md, and _lym/landing/summary.md: do they agree with each other and with the code?"
  - "internal/runpusher/holder.go (`keepStalledStderr`, `endHolder`): can a file that holds no SIGQUIT dump of the stalled holder be kept and logged as its stacks, or a real dump be lost, given that every spawned pusher of the target appends to the stderr file and a new lock holder truncates it?"
  - "internal/runpusher/holder.go (`lockOrTakeOver`): is a kept stacks file named in a log line on every path, including when `EndHolder` errs and when another pusher takes the freed lock first?"
  - "internal/runproc/end_test.go and the tests of internal/runpusher: does a test fail if any of these breaks: the caller and ancestor skip, the start-time match, the unlisted-pid return, a leader outliving the grace, a failed SIGQUIT send, ending the group left after the holder exits, and rejecting a stderr file without a dump?"
---

Round 2 looks at how the takeover ends the holder, which stacks file it keeps and names, and what pins that behaviour.
