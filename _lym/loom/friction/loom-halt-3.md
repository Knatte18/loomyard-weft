loom halted blocked at Parent-Align

```
landing escalate: the fixer of Parent-Align found a parent change that conflicts with a decision of the record; report: /home/knatte/Code/loomyard-LYMHUB/hub-view-board-cost/.lym/loom/Parent-Align-fixer-report.md; conflict: The parent's new `PATTERN-lym-release` entry, with its longer `PATTERN-strand-broker` entry, conflicts with the record's PATTERN changes: `PATTERN-hub-view` as the record words it, and the two cuts to `PATTERN-test-stand-ins` and `PATTERN-test-isolation` added after Discussion so that line would fit. Before the merge each side stayed under the 15564-byte headroom line: the task branch was at 15561 bytes and the parent at 15563, from a base of 15393. The merged PATTERN.md is 15731 bytes. That is under the 16384-byte hard cap, but `lym loom lint-pattern` fails from either base, the new merge base 3f71fd290 or the aligned tip 90a3bca: "overview grew to 15731 bytes from 15563, past the 15564-byte headroom line; cut 167 bytes". `lym gate test` lints only the working tree against HEAD, so it passes (tier0 and tier1 over hubview, viewcli, boardcli, boardengine, reportengine, runproc, viewconfig, hubboard, pattern and cmd/lym all pass). The verify gate does run the headroom lint from the merge base, and it would refuse the branch. Clearing the finding needs another 167 bytes cut. The record fixes the wording of the three entries it touches, and it permits no cut to any other entry. The parent can settle this in one of three ways: record further cuts of at least 167 bytes from named entries, with their detail moving to the background files; reword one of the record's fixed entries; or rule that the finding is no fault, since the merged tree answers only to the hard cap and neither side breached the line alone.; way forward: record the deciding decision with `lym loom decision add` in the task worktree, then `lym loom resume`; once the task's scope is closed, record the call as a ruling with `lym loom decision rule --by parent` and file only work the run does not do as a board note in the task's project, settle the conflict on the task branch so the record's decisions hold, then `lym loom resume`
```

producer: Parent-Align
state: blocked
anomaly: escalation-to-human
history_entries: 28
trace_file: /home/knatte/Code/loomyard-LYMHUB/hub-view-board-cost/.lym/logs/trace-20261215T085003Z-5a28df9cd97e9c3e-1701241.log

history:
- Preflight / done / 2026-12-15T06:51:05Z
- Record-Seed / done / 2026-12-15T06:51:06Z
- Ahead-Check / done / 2026-12-15T06:51:06Z
- Ahead-Await / done / 2026-12-15T06:51:07Z
- Drift-Baseline / skipped / 2026-12-15T06:51:17Z
- Parts-Write / skipped / 2026-12-15T06:51:17Z
- Parts-Plan-Write / skipped / 2026-12-15T06:51:17Z
- Plan-Write / done / 2026-12-15T07:11:00Z
- Plan-Bouncer / stuck / 2026-12-15T07:11:18Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-15T07:20:25Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-15T07:22:22Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-15T07:22:40Z
- Dependency-Await / done / 2026-12-15T07:22:50Z
- Drift-Await / skipped / 2026-12-15T07:22:50Z
- Drift-Expect / skipped / 2026-12-15T07:22:51Z
- Weave / stuck / 2026-12-15T08:12:03Z / repeats 1, last at 2026-12-15T08:13:40Z
- Plan-Burler-Review / goto / 2026-12-15T08:14:45Z
- Plan-Burler-Review / stuck / 2026-12-15T08:16:36Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-15T08:18:13Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-15T08:18:32Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-15T08:20:57Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-15T08:22:30Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-15T08:22:45Z
- Dependency-Await / done / 2026-12-15T08:22:55Z
- Drift-Await / skipped / 2026-12-15T08:22:56Z
- Drift-Expect / skipped / 2026-12-15T08:22:56Z
- Weave / done / 2026-12-15T08:50:03Z
- Parent-Align / stuck / 2026-12-15T08:54:51Z
