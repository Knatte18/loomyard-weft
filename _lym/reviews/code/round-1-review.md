---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/only.go#markedScope
    summary: A narrowed marked call silently overrides the caller's -run and silently drops targets that name no marked package, so a call selecting an unmarked test runs other tests and exits 0, the silent-success failure issue 298 asks to end.
    fix: "In markedScope, inside the len(request.targets) > 0 branch after the narrowing succeeds, print one stderr line with printLine(request.stderr, ...) naming the marked tests the guard step will run (the sorted names across request.marked) and each target that named no package holding one. When slices.ContainsFunc(request.args, isFilterFlag) holds, add to that line that the guard step's -run over those names replaces the caller's filter, and name the way forward for any other test: lym gate test --tier <its tier> <its package> -- -run '^<its name>$'. Add a row to the marked-key subtest in internal/gatecli/scopes_integration_test.go that calls --gate upkeep ./heldpkg ./lib -- -run TestOther and asserts the stderr line names TestHeld, ./lib and the replaced filter."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/darn/darn-fragment-make-change-gated.md:35
    summary: The added way forward hard-codes go test's -- -run filter in a fragment that is otherwise runner-neutral and also renders for .NET hubs, where -run selects nothing.
    fix: "Replace `-- -run '^<its name>$'` on line 35 with `-- <the args by which its tier's runner selects that one test>`, matching the runner-neutral wording of line 31, and keep the rest of the sentence (no `--gate`, which holds no test back)."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopes_integration_test.go:626
    summary: Most target spellings targetNamesDir adds have no row that fails if they break, nor does a narrowed marked call under -C or one where one of several targets names no marked package.
    fix: "Beside the existing --gate upkeep rows of the marked-key subtest, add rows: ./heldpkg/... runs -run ^(TestHeld)$; ./heldpkg/ runs the same; ./held is refused with no package that ./held names; heldpkg (no ./) is refused the same way; --gate upkeep -C nested . runs TestNestedHeld; ./heldpkg ./lib runs ./heldpkg with -run ^(TestHeld)$. Use the existing f.wantArgs and f.wantRefusal helpers."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/only.go:118
    summary: "The refusal and the package doc name the way forward as -- -run <its name>, unanchored, while the stencil names -- -run '^<its name>$'; the unanchored form runs every test whose name contains it."
    fix: "In the refusal string in markedScope (only.go:118) and in internal/gatecli/doc.go:296, write the way forward as `lym gate test --tier <its tier> <its package> -- -run '^<its name>$'`. Both stay Go-only, since a marked key needs the go scoper."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/only.go:116
    summary: For a target spelled as an absolute path, a parent-relative path, an import path or a mid-pattern wildcard, the refusal says no package that target names holds a marked test, even when that package does hold one.
    fix: "Extend the refusal text in markedScope with one clause: a target names a package only by its path relative to the module, such as ./internal/x or ./internal/x/..., so name the package that way. Keep the rest of the message."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:121
    summary: The scope-form paragraph still says explicit targets replace each run's {targets} and that targets no listed tier takes are refused, neither of which holds for a key of scope marked any more.
    fix: "After the sentence at doc.go:124 (Explicit targets that no listed tier's command takes are refused before any slot.), add: Beside a `--gate` key of scope `marked`, explicit targets instead narrow its guard step, as Held tests below says."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopes_integration_test.go:626
    summary: The diff makes a //lym:only listing failure refuse a marked call with explicit targets, where it warned before, and no row covers that.
    fix: "Beside the unlistable-module row of the marked-key subtest, which calls --gate upkeep with no targets, add the same call with ./heldpkg and assert the same guard-scan refusal."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/tierrun_test.go:376
    summary: No TestWithTimeoutMin row pins the cap boundary (a step of exactly wait plus timeoutMinPoll counts in full) or the first reading.
    fix: "Add a row with timeout 25 * time.Second, readings []time.Duration{0, 20 * time.Second}, readyPolls 1, wantPolls []time.Duration{timeoutMinPoll, 5 * time.Second}, named AStepOfExactlyOnePollPastItsWaitCountsInFull."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger section calls the door two-way without naming that gate.tiers.<tier>.timeout_min and gate.build.timeout_min now mean awake time rather than wall-clock time, a change to what a config setting means.
    fix: "Under ## Merge danger in _lym/landing/summary.md, add one line saying the two timeout_min settings now bound awake time only, that a hub's existing values stay valid in the same unit, and why the door is still two-way: no record or config file changes shape, and reverting restores the old count."
  - id: F10
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/gatecli/tierrun_test.go:212
    summary: If the suspend cap broke, ASuspendBetweenTwoPollsKeepsTheTimeLeftOnTheBound would hang until the test timeout instead of failing, since it reads wantPolls from a channel the cancelled goroutine stops feeding.
    fix: "In the TestWithTimeoutMin loop, replace got = append(got, <-polls) with a select over <-polls and <-ctx.Done(); on ctx.Done() break out of the loop, so the length mismatch fails the slices.Equal check."
---

The measuring stick is the board entry under `## Goal` of the decision record, which has no added entries.
Every goal point has a change that builds it: suspended time is left out of the tier bound, explicit targets beside a marked key run its marked tests under their files' tiers, and the darn step names a `--tier` call with no `--gate`.
The `--copies` refusal beside a marked key is forced by the narrowing, since a marked scope makes no listed invocation.
Both fix commits carry a `Root-Cause:` naming the defect their diff removes.
No test that existed at the review base is loosened: the removed `TestWithTimeoutMin` rows pinned the wall-clock behaviour the fix removes, and the rewritten `--gate upkeep ./heldpkg` row pinned the replacement the entry asks to end.
No finding is BLOCKING, so the verdict is APPROVED.

### [MEDIUM] A narrowed marked call overrides the caller's filter without a word

**Location:** `internal/gatecli/only.go#markedScope`
**Issue:** `guardStepRun` (`internal/gatecli/tierrun.go:900`) puts the caller's args first and the guard's `-run '^(<names>)$'` last, and go test keeps the last `-run`.
`withOnlyTests` (`internal/gatecli/only.go:73-76`) clears only `held` on a filter flag, never `marked`.
So `--gate upkeep ./pkg -- -run TestOther` for a test the key does not mark runs the key's marked tests instead and exits 0, and a target with no marked test beside one that has some is dropped silently.
The board entry's issue 298 is exactly a call that "reads as a successful run, yet the selected test never ran", and its fallback asks for a line on stderr.

### [MEDIUM] The darn step hard-codes go test's filter in a runner-neutral fragment

**Location:** `contracts/stencils/darn/darn-fragment-make-change-gated.md:35`
**Issue:** The fragment speaks of "one package or project" and "the args by which the tier's runner selects one class", and later handles `.NET` projects.
"A test of a tier the key does not run" occurs on a .NET hub too, where `-- -run '^<its name>$'` selects nothing.

### [MEDIUM] Target spellings and narrowed-call cases have no test row

**Location:** `internal/gatecli/scopes_integration_test.go:626`
**Issue:** Only `./heldpkg`, `./...` and a non-matching `./lib` are pinned.
Deleting the `/...` branch below the root (`only.go:162`), the relative-path check (`only.go:154`) or the `base+"/"` guard passes every test, and no row pins a narrowed marked call under `-C` or several targets with one unmatched.

### [LOW] The refusal and the stencil spell the way forward differently

**Location:** `internal/gatecli/only.go:118`
**Issue:** The refusal and `doc.go:296` say `-- -run <its name>`; the stencil says `-- -run '^<its name>$'`.
The unanchored form also runs every test whose name contains the given name.

### [LOW] The refusal misstates why an unaccepted target spelling matched nothing

**Location:** `internal/gatecli/only.go:116`
**Issue:** `targetNamesDir` (`only.go:152-163`) rejects an absolute path, `../x`, an import path and `./internal/gate...`, all of which go test accepts.
The refusal then says the named package holds no marked test, which may be false; the cause is the spelling.

### [LOW] The package doc's scope-form paragraph is stale for a marked key

**Location:** `internal/gatecli/doc.go:121`
**Issue:** Lines 121 and 124 state that explicit targets replace each run's `{targets}` and that targets no listed tier takes are refused.
For a key of scope `marked` the targets now narrow the guard step and no listed tier takes them.

### [LOW] The listing-failure refusal of a narrowed marked call is unpinned

**Location:** `internal/gatecli/scopes_integration_test.go:626`
**Issue:** `isMarkedCall` in `withOnlyTests` (`only.go:49`) now refuses a narrowed marked call whose module cannot be listed, where it warned before; the unlistable-module row calls `--gate upkeep` with no targets.

### [LOW] The cap boundary of withTimeoutMin is unpinned

**Location:** `internal/gatecli/tierrun_test.go:376`
**Issue:** No row has a step of exactly `wait+timeoutMinPoll`, so changing `>` to `>=` at `tierrun.go:262` passes every row.

### [LOW] The Merge danger section leaves out a config meaning change

**Location:** `_lym/landing/summary.md`
**Issue:** The rubric holds a `two-way` call to account when the diff changes what a config setting means.
`timeout_min` for tiers and the build changes from wall-clock time to awake time, and the section does not name it or say why the door stays two-way.

### [NIT] A broken suspend cap would hang the test rather than fail it

**Location:** `internal/gatecli/tierrun_test.go:212`
**Issue:** The loop blocks on `<-polls` for each want, and a goroutine that cancelled early sends no more.

## Rejected

- Correctness lens finding 3, a starved host undercounting the bound at `tierrun.go:262`: each late poll still counts its full wait, so the bound still ends, stretched only by the scheduling delay; a delay past ten seconds on every poll is no hang case, and telling it from a suspend on a clock that counts suspends needs a second clock the design trades away on purpose.
- The code-scope lens raised no finding; nothing to reject.

## Focus departures

- "Suspend exclusion beyond the tier bound": settled without a finding.
  The pre-tier ceiling (`context.WithTimeout`) and go test's own `-timeout` from `test_timeout_min` run on Go's runtime timers, which on Linux, where the issue arose, stand still through a suspend as the tier bound's clock does; the build bound and the copies prebuild share `withTimeoutMin`.
  On a platform whose monotonic clock counts a suspend, go test's `-timeout` can still fire after one; the board entry asks only about the tier timeout, so this is noted, not raised.
