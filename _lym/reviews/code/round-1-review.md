---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/testkit/testmain/gitentry.go:165
    summary: "The shared-temp .git check now prints \"testmain:machine finding, ...\" with no space, so gateslot's machineFindingOpen (\"testmain: machine finding, ...\") no longer matches it and the gate stops treating the line as non-failing."
    fix: "In internal/testkit/testmain/gitentry.go, change every format string that opens with \"testmain:\" to open with \"testmain: \" (colon then one space): lines 165, 167, 169 and 175 in describeGitEntry, and lines 188, 193, 195, 198 and 200 in removeStrayGitEntry. Do the same in internal/testkit/testmain/pushers.go at lines 34 and 44 (\"testmain:resolve\" and \"testmain:lym pushers\"). Then each line matches the constants in internal/gateslot/runlog.go:487-496 again, as the old \"tmuxkit: \" lines did. In internal/testkit/testmain/gitentry_test.go, make one machine-finding row's wantOutput hold the full opening \"testmain: machine finding, this package is not failed for it:\" (for example the row at line 85), so the prefix is pinned. Unverified: that this row fails once the space is dropped again; check it by reading the row's assertion (strings.Contains on the output)."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shedverbs/loop.go:555
    summary: Commit 7e3756835 makes recordTerminatingSignals wait up to signalDeliveryBound for a lym end's signal. No goal point asks for this, the commit has no body or trailer, and the change description does not mention it.
    fix: "The run's parent decides between two choices. (a) Keep the change: the parent records a ruling that keeps it in this task, and the fixer adds a bullet to _lym/landing/summary.md under \"## What changes\" naming the step loop's wait for a lym end's signal (internal/shedverbs/loop.go recordTerminatingSignals and signalDeliveryBound) and why this branch needs it. (b) Drop it: the fixer restores recordTerminatingSignals, its doc comment and the runLoop doc line to their state at b9ef024ac, deletes signalDeliveryBound, and removes the late field and the LymEndSignalDeliveredAfterTheStepChildEnded_LeavesNoEnvelope row from TestLoop_TerminatingSignalIsMarkedInTheLoopLog in internal/shedverbs/loop_test.go. The change is then filed as its own task. Unverified: whether a gate of this branch needs the change to pass; the commits give no reason."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengines/shuttleengines_test.go:25
    summary: "shuttleengines' tests start no tmux server but still import tmuxkit, for the pure ServerEnviron only. This breaks the goal that a package whose tests use no tmux imports no tmux kit, the rule the diff adds to pattern/PATTERN-test-isolation.md, and the change description's claim that only packages that start a tmux server import the kit."
    fix: "Move the ServerEnviron parity check out of shuttleengines. Add an external test file internal/testkit/tmuxkit/serverenviron_test.go in package tmuxkit_test, holding a tier0 test. The test builds the environ list of TestEnvScrub_MatchesTmuxkitServerEnviron and computes want from shuttleengines.EnvScrub().Apply less the trace id, strand name, parent and run-process keys, as now. It asserts tmuxkit.ServerEnviron(environ) equals want. In internal/shuttleengines/shuttleengines_test.go, delete that assertion and the tmuxkit import, keep the scrub and union checks, and rename the test to name what it then pins. Drop the cmd/lym/tierpurity_test.go:47 allowlist entry for shuttleengines_test.go, and add one for the new file if the tier0 scan flags it. Point pattern/PATTERN-test-isolation.md:169 at the new test. A test binary of internal/shuttleengines then links no tmuxkit. Unverified: that the scrub-key constants the test uses (logger.TraceIDEnv, pauserecord.RunProcessEnv) and EnvScrub are reachable from an external package (EnvScrub is exported; the other two were not read), and that the tier0 scan does not exempt internal/testkit/tmuxkit/."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-leaf-packages.md:167
    summary: The leaf-package rule document still says lymtemp imports internal/lock and that fswatch imports internal/logger to log fsnotify errors at Debug. The diff moved lymtemp onto internal/lock/oslock and removed fswatch's logger import and its log.
    fix: "In pattern/PATTERN-leaf-packages.md, change the internal/lymtemp section's line 167 to say it imports only the standard library and `internal/lock/oslock`, and `gofrs/flock` through it. In the internal/fswatch section, change line 172 to say it imports only the standard library and `github.com/fsnotify/fsnotify`. Delete the bullet at line 174 that admits `internal/logger`. In its place add a bullet saying an fsnotify error after the watch opens is dropped unlogged, so every test binary's entry point can watch a directory without the logger."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description calls the door two-way and the blast radius tests. Yet it states that a lym built before this change misreads the leaked-process and machine-finding lines of a test log this change writes. That makes it a log format another binary reads, which the summary spec makes one-way, and what breaks is the gate's rerun judgement, not tests alone."
    fix: "In _lym/landing/summary.md under \"## Merge danger\", set the line to \"**Door:** one-way\" and the blast-radius line to \"**Blast radius:** gate\"."
---

### [BLOCKING] The `.git` machine-finding lines lost the space the gate's log reader matches on

**Location:** `internal/testkit/testmain/gitentry.go:165`

**Issue:** The rename of the `tmuxkit: ` prefix wrote `testmain:` without the space in `gitentry.go` (lines 165, 167, 169, 175, 188–200) and in `pushers.go` (lines 34 and 44).
`main.go` kept the space, and `internal/gateslot/runlog.go:495` now expects `testmain: machine finding, this package is not failed for it:`.
`isNonFailingPackageLine` (`runlog.go:510`) no longer recognises a `.git` machine finding.
`leakedOutsideAnyTest` then refuses to treat a leak-only report as such when the report also holds one.
The gate reports the package as failed instead of rerunning it.
Before the change both sides used `tmuxkit: machine finding` and matched.
`gitentry_test.go` asserts only substrings after the prefix, so no test catches the mismatch.
Two lenses found this independently.

### [MEDIUM] An unrequested step-loop signal fix rides on this branch

**Location:** `internal/shedverbs/loop.go:555`

**Issue:** Commit 7e3756835 changes `recordTerminatingSignals` in two ways.
Once `LoopSpec.EndedBy` reports a lym end, `signalled` waits up to `signalDeliveryBound` (4s) for the signal before it answers false.
It also adds a `loop_test.go` row for a late delivery.
The board entry's Goal is about the test binaries' import closure and asks for nothing in the step loop.
No change of that goal forces this one.
The commit has no body, no `Root-Cause:` and no `Pattern-Departure:`, and `_lym/landing/summary.md` does not mention it.
The code itself ran correct in every case the correctness lens tried.
Keeping it needs the parent's ruling, so the finding is a decision.

### [MEDIUM] `shuttleengines` still imports the tmux kit without using tmux

**Location:** `internal/shuttleengines/shuttleengines_test.go:25`

**Issue:** The package's one tmuxkit use is `tmuxkit.ServerEnviron` (line 248), a pure environment filter.
`cmd/lym/tierpurity_test.go:47` allowlists that use as starting no server.
The Goal says a package whose tests use no tmux imports no tmux kit.
The diff writes the same rule into `pattern/PATTERN-test-isolation.md`.
The change description says only test packages that start a tmux server import `tmuxkit`.
Yet `shuttleengines`' test binary still links `tmuxkit` and its `agentname` import.
Moving `ServerEnviron` into `testmain` is no fix, since it reads `agentname` and would put that package back into every test binary.
So the parity check moves to `tmuxkit`'s side instead.
Two lenses found this; the scope lens rated it LOW, and it is kept at MEDIUM since it contradicts a rule the diff itself adds.

### [MEDIUM] `PATTERN-leaf-packages` still describes the old `lymtemp` and `fswatch` imports

**Location:** `pattern/PATTERN-leaf-packages.md:167`

**Issue:** The rule document lists `internal/lock` as `lymtemp`'s one lym import (line 167).
It also admits `internal/logger` into `fswatch` because fsnotify errors are logged at Debug (lines 172 and 174).
The diff changes both packages' imports and their own docs and leaf tests, but leaves this rule document stale.

### [MEDIUM] The merge danger understates a log format the gate reads

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The change description's own design decisions say a log written by a test binary of this change, read by a `lym` built before it, misses the leaked-process and machine-finding lines.
That lym then reports such a package as failed instead of rerunning it.
`loom-final-summary-spec.md` makes the door one-way for a record format another binary reads.
What breaks is the gate's judgement of a run, which `tests` does not cover.

## Rejected

- The code-scope lens's LOW `shuttleengines` finding is folded into F3, which covers the same import.
- The code-affected-set lens's BLOCKING prefix finding is the same defect as F1 and is folded into it.

## Focus departures

- "The change description: does it name, for each of the 13 closure packages, how many tested packages a change reaches before and after, and are the figures measured on the changed import graph?"
  The table names all 13 packages with before and after figures and states its method, `go list -test -deps` over the module at `b9ef024ac` and on the branch.
  I did not re-run that count: it needs a module-wide `go list`, which this session's rules refuse.
  I checked only the leaf closure behind the after figures, with `go list -deps` of `internal/testkit/testmain` and `internal/testkit/tmuxkit`.
  That matches the closure the summary names.
