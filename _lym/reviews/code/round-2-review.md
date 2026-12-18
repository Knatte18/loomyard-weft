---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: consistency
    location: internal/shedverbs/loop.go:555
    summary: "The parent's ruling keeps the signal-delivery wait in recordTerminatingSignals (internal/shedverbs/loop.go, signalDeliveryBound) on one condition. The change description must name the wait and why this branch needs it under What changes. The fix site is _lym/landing/summary.md, which still says nothing about the wait: a grep for signal, shedverbs or step loop in it finds nothing."
    fix: "Quoting the ruling: \"Ruled by parent on 2026-12-18, on finding F2: keep the signal-delivery wait in recordTerminatingSignals; the fixer names it and why this branch needs it under What changes in the change description\". The code change stays as it is. In _lym/landing/summary.md under \"## What changes\", add one bullet. The bullet says that a step loop (internal/shedverbs/loop.go, recordTerminatingSignals) now waits up to signalDeliveryBound, 4 seconds, for the terminating signal of a lym end that LoopSpec.EndedBy reports. It waits when the step child is seen dead before that signal arrives, so the loop writes no failed stop of its own and leaves the stop to the waiter's dead-loop stop. The bullet also says why this branch needs the wait. Unverified: the reason. Commit 7e3756835 has no body, so the fixer must establish the reason from the branch before writing it, for example the shedverbs test whose failure under testmain.Main the commit fixed. Name no reason the fixer cannot ground."
prior:
  - id: F1
    status: resolved
    answer: "Every finding line in internal/testkit/testmain/gitentry.go, pushers.go and main.go now opens with \"testmain: \", colon and space. So they match leakedProcessOpen, machineFindingOpen and removeRunDirectoryOpen in internal/gateslot/runlog.go:487-496. gitentry_test.go:85 pins the full opening \"testmain: machine finding, this package is not failed for it:\" through strings.Contains. main_integration_linux_test.go:198-199 and main_test.go:115 pin the leaked-process, earlier-run and remove-run-directory lines whole."
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: "The parity test is now tmuxkit's external TestServerEnviron_MatchesEveryEnginesScrub in internal/testkit/tmuxkit/serverenviron_test.go. shuttleengines_test.go no longer imports tmuxkit. The tierpurity allowlist entry and pattern/PATTERN-test-isolation.md:169 follow the move. Of all test binaries, go list -test -deps shows 15 that link tmuxkit, matching the summary's figure: tmuxkit's own, tmuxrec, the two reed research probes, and packages whose tests call tmuxkit.KillOnCleanup. shuttleengines and cmd/lym are not among them."
  - id: F4
    status: resolved
    answer: "pattern/PATTERN-leaf-packages.md now states that lymtemp imports the standard library and internal/lock/oslock, and fswatch the standard library and fsnotify. go list on Linux and on windows shows exactly those imports."
  - id: F5
    status: resolved
    answer: "Merge danger now reads Door one-way and Blast radius gate. The summary spec makes a format that another binary reads one-way, and that fits the stated case: an older lym misreads the new log lines. The gate's rerun judgement is what breaks."
---

### [MEDIUM] The change description does not name the step loop's signal-delivery wait that the parent's ruling keeps

**Location:** `internal/shedverbs/loop.go:555`, with the fix site `_lym/landing/summary.md` under `## What changes`

**Issue:** The parent's ruling kept commit 7e3756835, which makes `recordTerminatingSignals` wait up to `signalDeliveryBound` for a lym end's signal.
The ruling makes keeping it conditional on the change description naming the wait and why this branch needs it.
`_lym/landing/summary.md` still has no such bullet, so a reader of the change description cannot tell that this branch changes the step loop's stop path.
The code itself reads correctly: a late signal is awaited only when `LoopSpec.EndedBy` reports an end, the wait is bounded, and the new test row pins the late-delivery case.

## Focus questions settled

The focus questions were settled as follows:
- Log-line prefixes: all match the gateslot constants, and tests pin the full openings (prior F1 resolved).
- recordTerminatingSignals: the diff and the ruling agree, but the change description does not carry it (carried as F1).
- tmuxkit links: no test package that starts no tmux server links tmuxkit, and the pattern file and change description agree (prior F3 resolved).
- PATTERN-leaf-packages imports: they match the packages' actual imports (prior F4 resolved).
- Merge danger: the lines match the stated log-format dependence (prior F5 resolved).
