---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "Ruling arbiter-r1-de2c62 chose (b) and leaves the hold logic as it stands; its premise holds in the code (selfexec's changedTwice returns false on a new identity's first sighting and on a stat error, and holdsPassesForReexec then zeroes reexecHeldSince). None of the rewording or the test row it asks for is in the diff yet, so the finding is carried as consistency work."
  - id: F2
    status: open
    answer: "Ruling arbiter-r1-ef7bb3 accepts the one-morning estimate and keeps the five-minute bound, which narrows the finding to the one summary sentence. The summary does not carry that sentence yet."
  - id: F3
    status: resolved
    answer: "reexechold.go now logs the start line with the bound, prints the time the hold stood in the lift line, logs an end line with the time it stood on a tick that does not read the binary replaced, and its doc comment names these lines. Both hold subtests in passes_test.go assert the lines."
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: consistency
    location: internal/dobbyengine/reexechold.go:10
    summary: "Ruling arbiter-r1-de2c62 (choice b) is not carried out. The reexecHoldBound and holdsPassesForReexec doc comments, doc.go:50 ('for a fixed bound at most') and the summary's 'The hold now lasts five minutes at most' still describe one bound overall. They do not say that a further deploy or a failed stat during a hold ends it and starts a fresh bound. passes_test.go has no row for a false reading at minute four."
    fix: "Per the ruling, quoted: 'The fixer changes no hold logic. It rewords doc.go:50, the reexecHoldBound and holdsPassesForReexec doc comments and the summary's 'The hold now lasts five minutes at most' so they say each hold lasts the bound at most, and a further deploy or a failed stat during a hold ends it and starts a fresh bound. It adds a row to the new passes_test.go hold subtest where BinaryReplaced reads false for one tick at minute four and true again, asserting that passes run on that tick and a fresh five-minute hold starts after it.' Concretely: (1) In internal/dobbyengine/reexechold.go, add a sentence to the reexecHoldBound doc comment and to the holdsPassesForReexec doc comment saying each hold lasts reexecHoldBound at most, and that a tick that does not read the binary replaced, as after a further deploy or a failed stat, ends the hold so the next replaced reading starts a fresh bound. (2) In internal/dobbyengine/doc.go line 51, replace 'No pass starts till then, for a fixed bound at most;' with wording that says each hold lasts a fixed bound at most and a further deploy or a failed stat ends it and starts a fresh one. doc.go is exactly 1000 lines, the PATTERN-file-length cap, so the reword must not add a line: rewrite line 51 in place or fold it into line 50. (3) In _lym/landing/summary.md, reword 'The hold now lasts five minutes at most.' the same way. (4) In internal/dobbyengine/passes_test.go, extend the subtest 'a replaced binary's hold lifts once it stood five minutes, while the binary still reads replaced'. Drive BinaryReplaced through a variable, as the subtest above it does. At the tick 4m10s into the hold, set it false and assert the run's next pass spawns on that tick. Set it true again on the next tick and assert a fresh start line is logged and that the passes are held again. Then assert they start again only once the fresh hold has stood five minutes. Expected log lines on that path: the start line, then 'the hold for the re-exec ended after 4m10s: the lym binary did not read replaced on this tick', then the start line again. Unverified: whether the fake run needs its HistoryLen raised again so that a further pass is called for after the second spawn. Read passHarness and runningRun before setting the counts. Proof: lym gate test ./internal/dobbyengine."
  - id: F2
    carries: F2
    severity: LOW
    class: consistency
    location: "_lym/landing/summary.md#Why five minutes"
    summary: "Ruling arbiter-r1-ef7bb3 asks for one sentence in the summary's '## Why five minutes' section saying the figures cover one morning of 2026-12-19, not a day of landings. The section does not carry that sentence."
    fix: "Per the ruling, quoted: 'The fixer adds one sentence to the summary's '## Why five minutes' section saying the figures cover one morning of 2026-12-19, not a day of landings.' Add that sentence to _lym/landing/summary.md under '## Why five minutes', for example after 'These figures are estimates from landing times, since the log had no line for when a hold started.': 'They cover one morning of 2026-12-19, not a day of landings.' Change no code and keep reexecHoldBound at five minutes. Run lym loom validate-description afterwards."
---

### [MEDIUM] The ruling on a further deploy is not carried out in the docs or the tests

**Location:** `internal/dobbyengine/reexechold.go:10`, with `internal/dobbyengine/doc.go:51`, `_lym/landing/summary.md` and `internal/dobbyengine/passes_test.go`

**Issue:** The arbiter ruled choice (b): the bound applies per deploy, and the hold logic stays as it is.
The code matches that ruling.
In `selfexec`'s `changedTwice`, a new identity's first sighting or a stat error returns false.
On that false reading, `holdsPassesForReexec` zeroes `reexecHeldSince` and passes run for that tick.
The next replaced reading then starts a fresh hold.
The comments and the summary still describe one bound overall and leave this out:
`doc.go` says "No pass starts till then, for a fixed bound at most", the `reexecHoldBound` and `holdsPassesForReexec` doc comments name no restart, and the summary says "The hold now lasts five minutes at most".
No test row reads false at minute four and then true again, which the ruling also asks for.
`doc.go` sits at the 1000-line cap, so the reword has to fit without adding a line.

### [LOW] The summary does not say the figures cover one morning

**Location:** `_lym/landing/summary.md#Why five minutes`

**Issue:** The arbiter accepted the one-morning estimate as the measurement and asked for one sentence saying the figures cover one morning of 2026-12-19, not a day of landings.
The section says the figures are estimates from landing times, but it never says they cover only that morning.

## Rejected

- `recordOwnLog` in `passes_test.go` drops the path and rotate checks that `recordLog` makes. This is not raised: its doc comment gives the reason (the daemon rotates its own lines only while it holds its lock), the harness never takes that lock, and it is a test-only recorder, not a BLOCKING defect on a changed hunk.
- The commit `3dfe57afa` joins two lines of the landing-line bullet at `doc.go:501` to stay within the file-length cap. The wording is unchanged and the cap requires it, so it is not scope creep.
- The `reexecHeldSince` field comment in `loop.go` says it is zero "while the binary reads unchanged". It is also zeroed when the re-exec failed or `BinaryReplaced` is nil. In both cases the hold is off, so the comment does not mislead, and this is not BLOCKING.
