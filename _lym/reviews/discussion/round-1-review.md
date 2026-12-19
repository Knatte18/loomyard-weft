---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:112
    summary: D9 deletes every sleeping lock subtest of TestRun_LockOwnerAndWakeups, and the loop flow it keeps drives only the two refusals, so three rules lose their only test against the Goal's 'No rule is left untested'
    fix: "In D9, replace the sentence that deletes the sleeping subtests with one that keeps their rules as loop-flow steps under short injected waits. The steps are: a re-exec takes a lock released during its wait and owes no full pass (today `loop_test.go:462-479`); a re-exec whose record another dobby rewrites during the wait posts no notice (today `loop_test.go:439-460`, the one test of the suppress branch of `postRefusedReexec`); a record with this pid and no ticks reads as a re-exec, owes a full pass and gains the ticks (today `loop_test.go:517-532`). Have the step that releases the lock or rewrites the record do so after a hold of tens of milliseconds under a `ReexecLockWait` of a few hundred, in place of today's 600 ms hold and 1 to 3 s waits. Add the three steps to the D9 acceptance criterion. Unverified: whether a hook exists that would let the step release on the wait's start rather than after a fixed hold; `internal/dobbyengine` showed none."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:110
    summary: D9 says production passes lock.ProbeGrace into the new fresh-start wait field, but the dobby's only production Deps is built in internal/beamcli, which Scope puts Out, and D9 does not say what a zero field means
    fix: "In D9's first paragraph, replace 'and production passes the lock package's probe grace, so behaviour is unchanged' with: the field's zero value waits `lock.ProbeGrace`, as `Deps.ReexecLockWait`'s zero waits ten seconds, so the one production builder (`internal/beamcli/dobbydeps.go`, out of scope) leaves it unset and behaviour is unchanged; only tests set it. Name that zero rule in the D9 acceptance criterion too."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:122
    summary: D10's hub-copy figure counts copy-helper call sites in the source, which cannot see D5's per-row cuts, so the D5 criterion can fail on a correct cut or pass on one that copies more
    fix: "In D10's third bullet, define the figure as the copies the test files make, counted over the source: each call of `copyHub`, `copyRegistered` or `beamHub` (which calls `copyRegistered`) in `internal/battencli`'s test files, a call inside a table loop counted once per row of its table, read at the merge base through `git show` and at the tip. Name as the evidence that the count reaches the changed path the empty-object table in `catchupflow_integration_test.go`, whose one in-loop `copyRegistered` call counts once per row. Update the D5 acceptance criterion to name this per-row count."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:57
    summary: battencli's tier0 tests that prove rules through a wired battenCLI over newFakeReceiver (pause-cover refusal, pre-drive check, continue-pass, pre-step refusal kinds, window reopen) have no row or flow left, since D3 keeps only pure tables and the D7 guards in tier0 and D1 does not name their rules
    fix: "In D1's battencli bullet, add as candidates the rules of `TestBattenRun_RefusesWhileAPauseCoversTheSlug` (`pausehold_test.go:35`), `TestPreDriveCheck` (`predrive_test.go:54`), the continue-pass and resume-parked tests (`continue_pass_test.go:34`, `:182`), `TestBattenPreStep_RefusalKinds` (`step_test.go:76`) and the window reopen test (`reopen_window_test.go:100`), each split from its seam reads like the slot and park classifications. Or name in D3's battencli bullet the `tier1` flow that takes each. Keep D2's `tier0` rig to the receiver fake only if no kept test besides `TestBattenDriverDeps` needs it."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:160
    summary: The D9 criterion's 'fewer sleep seconds than the 3' is a sampled figure that moves with no change, as dobbyengine's own report rows show 3 and 0 on one tree
    fix: "In the D9 acceptance criterion, replace the sleep-seconds comparison with a check a reader can make on the tree: no test in `internal/dobbyengine` sets a lock wait, or holds a lock, longer than a bound the criterion names, and none calls `time.Sleep` for a lock. Keep the sleep figure only as a stated figure in the change description, read from `lym gate report`'s `package_costs` `tier0` row, with a note that it is sampled."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:139
    summary: The Auto-mode assumption and the support log reject a cap test because 'the cost baseline holds a package's counts', but the cost baseline counts no tests, and the project's own entry test-growth-guard plans the per-package test count baseline, which the record and Open risks do not name
    fix: "In the Auto-mode assumptions line, replace 'since the cost baseline holds a package's counts and the test-economy rule governs new tests' with: since the `test-cut` project's `test-growth-guard` entry adds a gate baseline of each package's top-level test and subtest count, which this cut lowers once it lands. In Open risks' second question, name `test-growth-guard` as the project's planned guard, so the parent answers against it. In `support-log.md`, correct the same reason in Rejected alternatives (the per-package cap bullet) and in Q5."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:111
    summary: "D9 says the loop flow drives the refusals with 'the package's injected clock', but the lock wait runs on wall time through lock.AcquireWriteLockWithin, and the rationale calls the re-exec subtests' waits production waits though they already inject ReexecLockWait"
    fix: "In D9, drop 'and the package's injected clock' and state that the waits are real and short. In D9's Rationale, say that the re-exec subtests wait test-chosen `ReexecLockWait` values and fixed holds (`loopLockHoldTime`, the 500 ms rewrite sleep), which the cut shortens, and that only the fresh-start subtest waits a production duration, `lock.ProbeGrace`."
  - id: F8
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:125
    summary: D10's after figure comes 'from a tier1 run of this change that ran the whole package', but a package_costs row carries no scope field, so nothing named shows the row came from a whole-package run
    fix: "In D10, after the sentence on `lym gate report --slug test-cut-dobby-batten`, name the evidence that the row's run covered the whole package: the same report's `calls` entry for that run, with its test counts and no test filter. Unverified: that `calls` records a filter; the reviewer read only the report's help, which says `calls` gives each gate call's test counts."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:154
    summary: "The D2 criterion says no other test file declares a harness or fake type, but battencli's testmain_integration_test.go declares pairPushCounter, the push-counting seam behind its TestMain, which D2 does not move"
    fix: "In the D2 acceptance criterion, name `internal/battencli/testmain_integration_test.go` and its TestMain seam types beside dobbyengine's `export_test.go` as allowed outside the rigs, or have D2's battencli bullet move `pairPushCounter` into the flow rig."
  - id: F10
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:31
    summary: D1 gives each unexported pure function its own tier0 table test, which the test-economy rule's 'an unexported helper is tested through the surface that uses it' does not admit, and D1 does not name the ground that admits it
    fix: "In D1, after 'Each such function gets a table-driven `tier0` test', state the ground: the board entry's method moves each rule into a pure function with a table test, in the package or a core package beside it; each table holds the many cases of one rule as rows, and a kept flow asserts the wiring, never a row's outcome again (D3)."
---

### [BLOCKING] D9 drops the only tests of three loop lock rules

**Location:** `_lym/discussion/decision-record.md:112`

**Issue:** D9 deletes every subtest of `TestRun_LockOwnerAndWakeups` that sleeps or holds a real lock, and the loop flow keeps only the fresh-start and re-exec refusals.
These rules then have no row or flow:
a re-exec takes a lock released during its wait (`internal/dobbyengine/loop_test.go:462-479`);
a re-exec whose record is rewritten during the wait posts nothing (`loop_test.go:439-460`, the one test of the suppress branch at `loop.go:408-410`);
a record with this pid and no ticks reads as a re-exec and owes a full pass (`loop_test.go:517-532`).
The board entry's Done-when and the Goal say no rule is left untested, and D9's deletions match no D6 clause.
Raised by three lenses: interactions, bound-breaker and walkthrough.

### [BLOCKING] D9's new wait field: production setter out of scope, zero value unstated

**Location:** `_lym/discussion/decision-record.md:110`

**Issue:** The only production `dobbyengine.Deps` is built at `internal/beamcli/dobbydeps.go:445`, which sets no lock wait, and Scope puts `internal/beamcli` Out.
`daemon.run` waits `lock.ProbeGrace` (250 ms, `internal/lock/lock.go:16`) on a fresh start today (`loop.go:392`).
A field whose zero means no wait refuses a fresh start at once under the unedited builder, which breaks the Constraint that production behaviour does not change.
Setting it in beamcli would take the run out of scope.
Raised by existing-paths, bound-breaker and interactions.

### [MEDIUM] The hub-copy figure counts source call sites, not copies

**Location:** `_lym/discussion/decision-record.md:122`

**Issue:** `TestHubCatchUpFlow_NamesTheBranchOrRefWhoseObjectIsEmpty` copies a hub per row from one `copyRegistered` call inside its loop (`internal/battencli/catchupflow_integration_test.go`, the loop after line 442).
A count over the source sees one copy there, and D5's "one hub case per kind mapping" can raise that count while the copies made fall.
The D5 criterion that rests on it shows nothing about the change.
Raised by every lens and by the handler.

### [MEDIUM] battencli's tier0 rule tests over the receiver fake have no home

**Location:** `_lym/discussion/decision-record.md:57`

**Issue:** D3 keeps only pure tables and the D7 guards in battencli's `tier0`, D2's `tier0` rig holds the receiver fake and nothing else, and D1 names only the beam, catch-up and dobby-reading rules.
The tests at `internal/battencli/pausehold_test.go:35`, `predrive_test.go:54`, `step_test.go:76` and the continue-pass and reopen-window tests build a wired `battenCLI` through `newFakeReceiver` (`run_test.go:64`) and prove rules no decision places.
Moving them into `tier1` flows would raise the git calls D5 cuts.

### [MEDIUM] The sleep-seconds criterion measures noise

**Location:** `_lym/discussion/decision-record.md:160`

**Issue:** `PATTERN-test-speed`'s background calls a package's sleep time sampled.
`lym gate report`'s `package_costs` shows dobbyengine's `tier2` baseline at 3 sleep seconds and its newest run at 0, with no change between them.
A criterion of "fewer than 3" can pass or fail on the sample alone.

### [MEDIUM] The cap-test pick rests on a false premise and misses test-growth-guard

**Location:** `_lym/discussion/decision-record.md:139`

**Issue:** The Auto-mode assumption says no cap test is needed "since the cost baseline holds a package's counts".
The cost baseline counts processes, git calls, sleep and CPU, never tests, and the `test-cut` project's `test-growth-guard` entry says so ("no limit counts tests: the cost baseline counts processes, git calls and time").
That entry plans a gate baseline of each package's test count, which is the project's answer to regrowth.
The record, the support log's Rejected alternatives and Q5, and Open risks' cap question do not name it; the support log's Turn 1 read list leaves it out.

### [LOW] D9's injected clock and production-wait rationale do not hold

**Location:** `_lym/discussion/decision-record.md:111`

**Issue:** `daemon.run` waits through `lock.AcquireWriteLockWithin` (`internal/lock/lock.go:41-45`) on wall time, and `Deps.Now` does not reach it.
The re-exec subtests already inject `ReexecLockWait` (`loop_test.go:421`, `:442`, `:465`, `:520`, `:537`), so their sleeps are test-chosen waits and holds, not production durations.

### [LOW] No evidence that the after row came from a whole-package run

**Location:** `_lym/discussion/decision-record.md:125`

**Issue:** A `package_costs` `latest` entry holds counts, kernel figures, host and time, with no scope, so a filtered run's row looks the same as a whole-package run's.

### [LOW] The D2 criterion is broken by a TestMain seam type

**Location:** `_lym/discussion/decision-record.md:154`

**Issue:** `internal/battencli/testmain_integration_test.go` declares `pairPushCounter`, the counter behind the TestMain push seam.
It sits in neither rig, and D2 does not move it, so the criterion fails on the tree D2 describes.

### [LOW] D1's row tests lack the ground the test-economy rule asks for

**Location:** `_lym/discussion/decision-record.md:31`

**Issue:** The test-economy rule says an unexported helper is tested through the surface that uses it.
D1 tests each unexported pure function directly.
The board entry's method admits this, but D1 does not say so, so a code review applying the rule would flag every row test.

## Rejected

- Open risk 1, the inventory handling across `test-cut` members: kept as a parent question, since it is a design difference with another run's record, which only the parent settles; no board note answers it.
- D4's claim that the two dobbyengine `tier1` tests start no process or git: held, since `package_costs` shows 0 processes and 0 git calls in dobbyengine's `tier1` row and neither file imports a spawning kit.
- D7's guard names and tiers: held, as each named test exists at `tier0`.
- D1's rationale that dobbyengine and battenshed make no git call: held against `package_costs`.

## Focus departures

- "D1 starting candidates: do the named rules exist in the code as decisions that can be split from their side effects without changing read order, lock scope or error mapping, and can each take package-declared kinds in place of another module's error or record?"
  The round checked the catch-up classification and the loop's lock-wait choice, not each named candidate.
  D1 leaves the confirmation of each candidate to the plan, which reads the code at plan-level detail the writer was told not to gather, so no finding was raised on the unread candidates.
