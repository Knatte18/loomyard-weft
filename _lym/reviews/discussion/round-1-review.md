---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:130
    summary: D7 reads the before and after tier1 figures from lym gate report's package_costs, which holds only hub baselines per tier, tier 2 for these four packages, with no tier1 row and no per-run cost; the before call can also be carried and measure nothing, so the done-when figures and the D5 process-count criterion are never measured by the run
    fix: "In D7, replace the package_costs source with a reader that reports the per-package cost counts of one named gate call, and pin it with the command run and the output it gave. Unverified: no such reader was found here; `lym gate report --help` documents `calls` (test counts per call) and `tier_runs` (cpu_seconds summed from package_costs), and `lym gate report --slug test-cut-shuttle` gave package_costs rows for the four shuttle packages only at `tier: 2`, with only the keys baseline, package and tier. If no verb reports one call's counts, D7 instead states the figures as the hub's tier2 baseline before and the baseline the landing sets after, and the D5 process-count bullet compares those two. Either way D7 requires `--no-carry` on the before and after calls (`lym gate test --help`: run every tier of the call even where its last green run covers the unchanged tree), and the D7 Review bullet asks for evidence the tier ran, such as the call's test counts from `calls`. In Constraints, relabel the cost columns and their source line: the 82 and 26 are tier 2 baselines, not a latest tier1 row."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:67
    summary: D4 folds the specialised fake engines into one fakeEngine set by options for capabilities, but production detects each capability by Go type assertion, so no option can make a capability absent; the absent branches need distinct types, which the D4 Review bullet's ban on test files declaring a fake engine type rules out or leaves unclear
    fix: "In D4's root-package bullet, state that capabilities stay opt-in by type: the rig file set (fakes_test.go, fixture_test.go) holds one wrapper type per capability set the tests need, embedding fakeEngine, and options set only scripted data such as panes, events and failures. In the D4 Review acceptance bullet, change the ban to: no test file outside the package's rig files declares a fake engine, fake reed or pane wrapper type. Evidence: crashresume.go:31 and :111, accountrelaunch.go:58, interruptguard.go:70-72 assert capabilities by type; fakes_test.go:540-546 says resumeFakeEngine exists so the plain fake keeps satisfying Engine alone."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:44
    summary: D2's family list rests on an unchecked claim that each family is entangled in a run loop and separable; the attach disposition is already the pure dispositionCandidate with a direct table test and audited marker returns, the wait classification is partly split already, and since the plan picks the moves, a run that moves none still meets every criterion and no reviewer can tell which rules had to become pure functions
    fix: "In D2, settle each listed family here rather than leaving it to the plan: for each, name the function that holds the decision today and say whether it moves, folds only (already pure, or its move would change a counted return), or stays in its loop. Drop the attach disposition from the movable list and name it under the fold-only clause (attach.go:509 dispositionCandidate and attach.go:594 leftoverThenAgeVerdict are pure, attach_asking_test.go:48 table-tests the former, completionsignal_enforcement_test.go:107-110 audits their returns). Note that classifyStartupWindow and classifyDeadlineExpiry (wait.go:1738, :1750) are already separate audited methods. Then make the D2 acceptance bullet name the families that must end as pure functions with a tier0 table test, so a run that moves none fails it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:106
    summary: D6 deletes a narrow test when a row or flow covers its rule, and D5 deletes a parser test when a corpus case covers it, but neither defines cover as asserting the same outcome, and D5's one-command-per-kind tier1 tables drop shell-side branches only a run can reach, so a critical rule can lose its only catching test against the Goal
    fix: "In D6's first Deleted bullet and D5's corpus bullet, define cover: a kept row, flow or corpus case asserts the same outcome the deleted test asserts, over a case that reaches the same branch; otherwise the case becomes a row of the kept test. Add to D6 the test-economy rule's other ground: a case that guards something critical (lands wrong code, loses data, or corrupts a record or run state) keeps a row even when it did not break before. In both tier1 bullets of D5, replace one rendered command of each kind with one rendered command per kind and per shell-side branch the replaced tests assert, as rows of the one table; example: TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands at hookcmd_integration_test.go:614 has the rows FlagStands, AnotherStrandsFlag, EmptyName and UnsetName, which no tier0 row can reach. Add a D6 Review criterion that the per-package list names, for each deleted test, the kept assertion that fails on its break."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:65
    summary: D3's bound says the unedited tripwire still fails on an added exit, but D2 puts each moved rule in a new file, which the scan never reads, so a moved function that returns a negative-verdict marker trips nothing and D3's never-a-verdict rule has no check
    fix: "In D3, rewrite the Bound to state what it covers: the tripwire still fails on an added exit or a dropped guard in its six scanned files, and it does not read the new files D2 creates. Add a Review acceptance bullet for D3: no function in a new file D2 creates returns a negative-verdict marker the scan lists (OutcomeDied, OutcomeTimeout, OutcomeAPIError, verdictRespawnEligible, verdictError, runOutcomeStopped, errStrandNotTracked, errStrandPaneBindingCleared) or an Errorf. Evidence: completionsignal_enforcement_test.go:36 lists the scanned files, and forEachScannedFunc reads only those."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:123
    summary: D6 keeps every recording still read by a tier0 test while deleting narrow tests that are a recording's only reader, and never says what happens to that read or which testdata files count as recordings
    fix: "In D6's recording bullet, add: when a deleted test is the only reader of a recording, the row or flow that takes its rule reads that recording. Mark which testdata directories hold recordings by the bullet's own test (names its source or carries a real session's ids), so the plan can tell a kept recording from an unread hand-written fixture. Unverified: the readers per file were listed by the interactions lens's grep (claudeengine testdata pane-*.txt read by session_test.go and startup_test.go, fork-*.jsonl by the audit_*_test.go files, usage-*.jsonl by usage_test.go); this review did not re-run it."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:42
    summary: D2 and its Review criterion say a shrunk ratchet-listed file's entry is lowered, but the ratchet fails a listed file that drops within the 1000-line cap until its entry is removed, and send.go sits at 1037
    fix: "In D2 and in the D2 Review acceptance bullet, change lowered to its new length to: lowered to its new length, or removed once the file is within the 1000-line cap. Evidence: cmd/lym/filelength_test.go:81 reports within the cap; remove its ratchet entry, and :51 lists send.go at 1037."
  - id: F8
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:196
    summary: The D5 tier1 process-count criterion assumes the replaced tests' processes are counted, but RunPluginHook starts sh through exec.CommandContext, not execkit, so its process goes uncounted today, and moving that kind into an execkit table can raise the count without a cost change; the support log rejected this point on a false reason
    fix: "In the D5 process-count acceptance bullet, state that the comparison counts only processes the test itself starts through execkit, and that a hook kind whose replaced test ran it through production code (pluginhook.go:196, exec.CommandContext) is excluded from it or noted in the change description. Evidence: pluginhook_integration_test.go:68 calls RunPluginHook; PATTERN-test-speed says a process the code under test starts outside git goes uncounted."
  - id: F9
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:97
    summary: D5 keeps one sandbox probe exec case and moves the exit mapping to tier0 rows, but the mapping rests on how exec reports a signalled or missing executable, which the tier1 rows ProbeSignalled and ExecutableMissing pin today and a fact-struct row cannot
    fix: "In D5's codexengine tier1 bullet, keep the exec cases that pin the tool fact the mapping reads, ExecutableMissing and ProbeSignalled (sandbox_test.go:43-44), as rows of the one kept exec test, and move to tier0 rows only the mapping of an exit status the exec already returned. Evidence: sandbox.go reads errors.As(err, &exitErr) and exitErr.ExitCode() < 0 to tell a probe that did not run."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:180
    summary: The second Open risks item is addressed to the parent but asks nothing, so the parent cannot tell what call it is to make
    fix: "Rewrite the item as the question it raises, for example: For the parent: should a test-cut note be filed for internal/shuttleengines, internal/shuttleparity and internal/shuttlecli, which lie outside this entry's touch path and which no other test-cut entry names? Or drop the item, since the support log's Rejected alternatives already records why they are out."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:174
    summary: Open risks says tent-policy-agent-cache is at Plan-Burler-Review; the board shows it running at Plan-Burler-Fix
    fix: "In the first Open risks item, replace at Plan-Burler-Review with in Plan, or with its current state as lym board get tent-policy-agent-cache shows it."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:32
    summary: D1 says one of bashlookup's two tests is already a table; both TestIsReadOnlyLookup and TestLineRangeFile are tables
    fix: "In D1, change one already a table to both already tables."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:92
    summary: D5's claudeengine tier1 table runs each kind under sh, but the env-file test it replaces runs its command under bash -c
    fix: "In D5's claudeengine tier1 bullet, change under sh to under the shell each replaced test ran it in (sh, or bash for the env-file kind, envfile_integration_test.go:110)."
---

### [BLOCKING] D7's cost source does not report what the run measures

**Location:** `_lym/discussion/decision-record.md:130`, with the Constraints table at line 153 and the D5 process-count bullet.

**Issue:** `lym gate report --slug test-cut-shuttle` returns, for the four shuttle packages, only `tier: 2` hub baselines (`claudeengine` 82 processes, `codexengine` 26), each with the keys `baseline`, `package` and `tier`.
There is no tier1 row and no newest cost.
`PATTERN-test-speed` sets a baseline only at landing, so the run's own before and after calls never appear there, and the D5 criterion compares the same baseline with itself.
The before call over an unchanged tree may also be carried, since D7 does not ask for `--no-carry`.
The board's done-when asks for these figures, and the record's prescribed measurement cannot produce them.
The Constraints table's tier1 label is wrong for the same reason.

### [MEDIUM] D4's options cannot remove a capability

**Location:** `_lym/discussion/decision-record.md:67`

**Issue:** Production picks branches by `engine.(SessionResumer)`, `engine.(AccountSwitcher)` and similar assertions.
One `fakeEngine` with every method makes each absent branch unreachable, so wrapper types must stay.
The D4 Review bullet's ban on fake types in test files then contradicts the fold.

### [MEDIUM] D2's families are unchecked, and its criterion passes with no move

**Location:** `_lym/discussion/decision-record.md:44`

**Issue:** The list hands the plan the choice of which rules move.
One listed family, the attach disposition, is already pure, table-tested and audited.
The wait classification is partly split already.
The D2 criterion holds for whatever moved, so zero moves meets it, and the reviewer cannot tell from the record which rules had to become pure functions.
Each family's status is a fact the design rests on, and the writer can settle it from the functions named in the fix.

### [MEDIUM] Deletion by cover can drop a rule's only test

**Location:** `_lym/discussion/decision-record.md:106`

**Issue:** Cover is undefined, so a flow or corpus case that reaches a rule without asserting its outcome would license deleting the test that does assert it.
The one-command-per-kind tier1 tables drop shell-side branches, such as the wrong-strand arm of the creel mail hook, which no tier0 row reaches.
D6 also leaves out the test-economy rule's critical-case ground.

### [MEDIUM] D3's bound overstates what the tripwire still catches

**Location:** `_lym/discussion/decision-record.md:65`

**Issue:** The scan reads six named files.
D2's new files sit outside them, so an added exit there goes unseen, and D3's rule that a pure function returns no verdict has no check.

### [LOW] Recordings whose only reader is deleted

**Location:** `_lym/discussion/decision-record.md:123`

**Issue:** D6's keep rule and its deletions can collide on a recording that only a deleted narrow test reads, and the record does not resolve the collision.

### [LOW] A ratchet entry is removed, not lowered, under the cap

**Location:** `_lym/discussion/decision-record.md:42`

**Issue:** `cmd/lym/filelength_test.go:81` fails a listed file within the cap until its entry goes.

### [LOW] The process-count criterion counts a different set after the cut

**Location:** `_lym/discussion/decision-record.md:196`

**Issue:** The plugin-hook test's `sh` starts through production `exec.CommandContext` and goes uncounted, so the comparison can move without a cost change.
The support log rejected this point with the claim that the kit counts the process, and the code disproves that claim.

### [LOW] The sandbox exit mapping loses its tool pin

**Location:** `_lym/discussion/decision-record.md:97`

**Issue:** A killed or missing probe reaches the mapping only through how `exec` reports it, which only a real exec row pins.

### [LOW] An Open risks item asks the parent nothing

**Location:** `_lym/discussion/decision-record.md:180`

**Issue:** The item states a fact and poses no question.

### [NIT] Stale stage of tent-policy-agent-cache

**Location:** `_lym/discussion/decision-record.md:174`

**Issue:** The board shows Plan-Burler-Fix.

### [NIT] Both bashlookup tests are tables

**Location:** `_lym/discussion/decision-record.md:32`

**Issue:** D1 says only one is.

### [NIT] The env-file kind runs under bash

**Location:** `_lym/discussion/decision-record.md:92`

**Issue:** D5 says every kind runs under `sh`.

## Rejected

- interactions F4, walkthrough 5 and bound-breaker F2 (the attach disposition is already pure): merged into F3, not dropped.
- interactions F3, bound-breaker F4, walkthrough 1 and existing-paths 2: merged into F1.
- bound-breaker F7's claim on the first Open risks item's dependency question: kept only as the stale-stage NIT. The question whether to depend on `tent-policy-agent-cache` is the parent's to answer, since a run never changes its own task's board entry, and the item poses it properly.

Focus entries, verdicts in brief:
the D2/D3 separability facts are partly unchecked (F3, F5);
which rules must move cannot be told from the record (F3);
the deletion conditions fall short of the test-economy rule (F4);
"one rig" conflicts with Go's method sets (F2);
the measurement does not reach the run's calls (F1, F8);
the code claims are mostly right, with the bashlookup, attach and `sh` slips (F3, F12, F13);
of the Open risks items, the overlap question is properly the parent's and the second item asks nothing (F10, F11).
