---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/scopes_integration_test.go:268
    summary: "The folded dotnet step runs --card while cs/Lib/Circle.cs is still edited, so a --card call that derived its scope from the diff and not from the card's target would pass; the removed step ran it over an unedited tree and would have failed"
    fix: "In the step \"under dotnet a computed scope, and --card with a member glyph target, ...\" of TestGateTest_ScopeFlows, restore the seed text before the card call. Right before `f.writeCardPlan(t, \"csharp\")` add a comment line `// The diff is empty again, so only the card's target can select the class.` and the call `f.edit(t, \"cs/Lib/Circle.cs\", \"namespace Lib;\\n\\npublic class Circle { }\\n\")`, whose content is the file's seed text in newScopesHub (internal/gatecli/rig_test.go). It starts no process. The first call ran on a dirty tree, so it left no green record that could carry the card call. Unverified: that the step then fails with dotnetScope's card branch broken, since this review edits no code."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmrun_integration_linux_test.go:1345
    summary: "The board entry asks to build the live farm once for flows that can share it, but the diff shares no live farm: TestFarmLeaseFlowsOnOneLiveFarm and TestFarmWorktreeFlowsOnOneLiveFarm still start one each, and no added entry or ruling drops that part"
    fix: "Leave the code in place and defer the finding to the run's parent, who picks one of two choices. (1) Accept the gap: the live farm tests stay as they are, because the running branch peer-join-and-roles changes farmpeerlink_integration_linux_test.go, pair_integration_linux_test.go and three lines of farmrun_integration_linux_test.go. (2) Build it: run matchLocalAndSeeTheWorktree and getTheModulesItLacks on the rig of TestFarmLeaseFlowsOnOneLiveFarm, with tier4 to tier7 declared before rig.pair, and delete TestFarmWorktreeFlowsOnOneLiveFarm. Unverified for choice 2: that these flows hold under the lease flow's one local slot and two-slot peer policy, and that the lease flows still hold after seeTheWorktree has committed to the prime and changed its exclude settings and matchLocalAndSeeTheWorktree has made ./pkg fail."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/README.md:647
    summary: "The changed outcome line joins two clauses with a semicolon on one line of 176 characters, against the rule of one break after such a semicolon and at most 120 characters"
    fix: "Break the line after `under the same rule;` and put `the two rows that close W10 in `internal/websterengine` are still to be added.` on a line of its own with the same two-space indent, as docs/research/test-cut-fault-study.md lines 13 and 14 do."
---

The diff changes only tests and two research documents, and no production code.
The changed tests pass: `lym gate test --tier 1 ./internal/gatecli` with a filter on the seven changed or affected top-level tests ran 147 tests, all passed.
No production code was broken on purpose to see a test fail, so the statements below on what a break would do come from reading.

### [MEDIUM] The folded dotnet `--card` call no longer shows that the card's target selects the class

**Location:** `internal/gatecli/scopes_integration_test.go:268`

**Issue:** The removed step ran `--card 1` over a tree with no edit, so the test class could only come from the card's target `Lib#Circle.Area`.
The folded step first edits `cs/Lib/Circle.cs` and leaves the edit in place.
The diff now selects the same project and filter as the card does.
The run record's `card` form does not tell the two apart: `diffScopeByDir` in `internal/gatecli/dotnetscope.go` returns the form it is handed.
A break that sent a card call into the diff derivation would therefore pass.
Production code is right today, since `dotnetScope` derives the card form from the seeds alone.
No other test in the package makes a dotnet `--card` call, and `TestDeriveCards` in `internal/dotnetimpact` covers the derivation, not the call that reaches it.

### [MEDIUM] The live farm part of the entry is not done and no one has ruled on it

**Location:** `internal/gatecli/farmrun_integration_linux_test.go:1345`

**Issue:** The entry says: "Build the live farm, the hub and the worktree fixtures once for flows that can share them, instead of once per test."
The hubs and repositories are shared, and the farms are not.
The change description says so openly and gives a reason, that other work is changing the same files.
That reason is partly true: `peer-join-and-roles` changes three lines of `farmrun_integration_linux_test.go` and more of two other farm test files.
The two flows named here use the same kind of rig, so they are candidates, but their needs differ and I could not establish that one farm serves both.
The python and dotnet farm tests keep caches of their own, and the listener life cycle test replaces its listener, so they are weaker candidates.

### [NIT] The index's changed outcome line is not broken after its semicolon

**Location:** `docs/research/README.md:647`

**Issue:** The line holds "the live flows of `internal/gatecli` were folded and their fixtures shared under the same rule;" and the W10 clause together.
The same text in the study's preamble is broken correctly.

## Focus answers

- **Removed and folded scope steps.**
  - Each removed step has a kept step or row that makes its case, apart from the dotnet `--card` point in F1.
  - The `diff_only` call over a class no test names rests on `DecideFilteredShare_NoTestsWithNoSharedBuildIsEmpty`, which holds what the commit message says.
  - The unedited Go `--card` call rests on the rows of `TestPlanTierRuns` and `TestWithEditedTiers`. The timeout step of `TestGateTest_FailureAndObserverFlows` also still makes such a call live.
  - The kept steps still make both `--card` refusals.
- **The two-tier edit step.**
  After tier0, HEAD is unchanged and the tree is dirty; after tier1, the tree is clean and HEAD has moved.
  A break in either read alone would record one tier and fail the step.
- **Merged steps and state left by earlier calls.**
  - Held tests: the tree is dirty from untracked files, so nothing carries.
  - Replaced module: the prime stays dirty, and the pair's edit does not reach it.
  - Dotnet: F1.
- **`reset` and `primeChanged`.**
  Every change a step makes to the prime's files or commits goes through `commitOnPrime` or `editPrime`, and `reset` always removes the prime's plan.
- **Detached runner and `BuildWorktree`.**
  The abandoned-record check is tied to its step by `record.Start.After(stepStart)`.
  `BuildWorktree` is the last step, so its `source.txt` reaches no other.
- **Green and red-first tables.**
  Each row writes its own files, names its base and its changed paths, and removes `.venv` or `node_modules` first.
  Read row by row, each also holds when run alone.
- **Farm route.**
  The local start is recorded before the command that makes the marker, and the farm run ends after the marker, so the ordering assertion holds and can still fail.
  If the shared repository's first use fails, every later row fails too.
  The run directory is removed by `testmain.Main`.
- **Claims.**
  - `lym gate report` shows 1,438 tests discovered in the earlier call and 1,432 in the later one, and 2,899 processes and 2,608 git calls for the newest tier 2 run. These match the description.
  - It no longer shows the earlier run's 3,140 processes and 2,845 git calls, nor the flow's 577 and 474, so I did not confirm those.
  - "No row is removed" and "No test is removed" hold for the commits that say them.
- **Research documents.**
  The outcome lines state what was done; F3 is the one line-rule point.

## Rejected

- `lens:code-scope` F2, the opening measurement is not shown: the entry's Check section asks for the package's test count, processes and git calls, which the description reports. The spec for the description bars telling how the work was done, and the two rankings are no claim of improvement.
- `lens:code-scope` F3, the race fix traces to no goal point: the race failed a row in the run's own "before" measurement, the fix touches only that row's test support, and the assertion is unchanged. Fixing a failing test met on the way is part of leaving the tests green.
