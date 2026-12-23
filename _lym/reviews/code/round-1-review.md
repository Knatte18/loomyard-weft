---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/fabriccore/cleanup_test.go:75
    origin: lens:code-correctness
    summary: "The rebuilt cleanup and remote-sweep walks no longer fail when a read is asked for outside the lock, an order D7 keeps as a guard"
    fix: "In the onRead closure of walkCleanup (internal/fabriccore/cleanup_test.go) name the fields parameter, and before `snapshot.Cleanup = facts` call t.Fatalf unless `snapshot.Phases[len(snapshot.Phases)-1] == fabriccore.PhaseUnderLock` and `slices.Equal(fields, []fabriccore.Field{fabriccore.FieldCleanup})`. Do the same at the top of the onRead closure of walkRemoteWarp (internal/fabriccore/remotewarp_test.go) with fabriccore.FieldRemoteWarp. Both files already import slices, and walkFlow appends the phase before it calls onRead. Unverified, since no fault was injected: that each walk then fails once PhaseUnderLock is changed to PhasePreLock in CleanupOrphan, and in the second read of RemoteWarpDelete."
  - id: F2
    severity: MEDIUM
    class: scope
    location: internal/fabriccore/reconcile_test.go:148
    origin: handler
    summary: "The sweep's stops on unread wired names and on an unread anchor layout lost their only rows, and without the first stop a blank anchor marker is committed"
    fix: "In TestReconcileSweepFlow add two copies of `unmarked` beside `treeless`: `unnamed` with TreeAnchorRead true and NamesError \"boom\", and `unlaid` with MarkerLayoutError \"boom\". Add two rows to the checkFlowEnds table beside UnreadTreeAnchorCommitsNone: {\"UnreadWiredNamesCommitNoAnchor\", standing(unnamed, done(restore)...), finished, result(unmanaged, \"\", \"record the anchor: load fabric config: boom\")} and {\"UnreadAnchorLayoutWiresNothing\", standing(unlaid, done(restore)...), finished, result(unmanaged, \"\", \"read the anchor: boom\")}. Unverified, since no fault was injected: that each row fails once its case is removed from settleReconcileMarker."
  - id: F3
    severity: MEDIUM
    class: scope
    location: internal/fabriccore/cloneflow_test.go:151
    origin: lens:code-scope
    summary: "The clone's refusal of an invalid shortname lost its only row, and the runner writes the shortname to the board without checking it"
    fix: "Add a row to the stops table of TestCloneFlow, ahead of DifferingShortname: {\"InvalidShortname\", after(two, twoRead, func(f *fabriccore.CloneFacts) { f.ShortnameErr = failure }), \"failed\"}. Unverified, since no fault was injected: that the row fails once cloneShortnameStop stops returning ShortnameErr."
  - id: F4
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md:29
    origin: handler
    summary: "No Loosened-Check line names a measured cause, and 9dd1a2bb8 and the whole-test removals carry no line at all"
    fix: "Leave the removals the decision record asks for in place and defer this finding to the run's parent. D7 asks for them, and the commits and the change description hold no figure that names a cause for any one of them. The parent decides whether D7 together with the change description's list of removed tests is enough."
  - id: F5
    severity: LOW
    class: scope
    location: internal/fabriccore/junctions_test.go:41
    origin: lens:code-scope
    summary: "The wiring verb's stop on an unresolved junction target lost its row; the row that remains drives the removal rule"
    fix: "Add a row to the Junction table of TestJunctionRules, beside RealDirectoryStops: {\"UnresolvedTargetStops\", fabriccore.JudgeJunction, unresolved, \"\", \"cannot validate junction target\"}. The variable `unresolved` already stands in that subtest. Unverified, since no fault was injected: that the row fails once the TargetResolves case is removed from JudgeJunction."
  - id: F6
    severity: LOW
    class: scope
    location: internal/fabriccore/add_test.go:239
    origin: lens:code-correctness
    summary: "The AdoptCheckedOut stop passes with the code-worktree half of FindAdoptCheckedOut deleted, since its one code entry is prunable"
    fix: "Add a second row beside it in the Stops table of TestAddFlow, named AdoptCodeCheckedOut, whose change sets f.Held = fabriccore.FindAdoptCheckedOut([]fabriclayout.WorktreeEntry{{Path: \"/held\", Branch: \"pt\"}}, nil, \"pt\", \"pt-weft\"), with want fabriccore.AddRefusalAdoptCheckedOut. Unverified, since no fault was injected: that the row fails once the loop over codeEntries is removed."
  - id: F7
    severity: LOW
    class: design
    location: internal/fabriccore/flowwalk_test.go:24
    origin: lens:code-correctness
    summary: "walkFlow keeps the phase of a failed read, which the engine and the old teardown walk do not, and returns a refusal as a clean end"
    fix: "In walkFlow add a first case `answer.Refusal != nil` that calls t.Fatalf with the refusal. In the phase case take len(snapshot.ReadFailures) before onRead runs, and after it drop the phase just appended when that length grew. Keep the append ahead of onRead, since walkAdd reads the phase there. Add to the doc comment that a refusal fails the test and that a phase whose read failed is not kept. Unverified: that the existing walks still pass; the old walkTeardown handled a failed read this way."
  - id: F8
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:38
    origin: lens:code-affected-set
    summary: "The change description claims cover for the name sets that the filter of hub-reserved names does not have, and does not say that two unwire fields are untested"
    fix: "In the row for TestJunctionNameSets and TestAnchorJoin add that the filter of hub-reserved names is untested. In the paragraph at line 46 add that the unwire report's weft_content and git_exclude values are untested. After the other fixes of this round, bring the test-line figure (from `wc -l` over internal/fabriccore/*_test.go) and the count in `All 1723 tests and subtests` (from `lym gate test ./internal/fabriccore`) up to date."
---

The two fields are gone, no production symbol was added, and `lym gate test ./internal/fabriccore` passed all 1723 tests and subtests on the reviewed tree.
The trimming follows D7.
The findings are rows that alone guarded a refusal or a record, and lock checks that were lost when the walks moved to the shared driver.
Faults were traced by reading and none was injected.

### [MEDIUM] Two rebuilt walks no longer check the lock

**Location:** `internal/fabriccore/cleanup_test.go:75`, `internal/fabriccore/remotewarp_test.go` (`walkRemoteWarp`)

**Issue:** Both old drivers failed unless each read came in `PhaseUnderLock` and asked for the expected field.
The new closures ignore the fields and never look at the phase.
Changing the second read of `RemoteWarpDelete`, or both uses in `CleanupOrphan`, to `PhasePreLock` gives the same trace, so the tests pass.
D7 lists "lock before read" among the orders that are guards.

### [MEDIUM] The sweep can commit a blank anchor unseen

**Location:** `internal/fabriccore/reconcile_test.go:148`

**Issue:** The base rows `UnreadWiredNamesForTheAnchor` and `UnreadAnchorLayout` are gone, and no test sets `NamesError` or `MarkerLayoutError` now.
When the wired names cannot be read, the engine's `readTreeAnchor` returns with an empty anchor.
Without the `NamesError` stop the rule would list the marker commit with that empty anchor, and `commitAnchorMarker` writes it without checking.
Without the `MarkerLayoutError` stop the sweep would go on with a pair whose layout was not read.
The first is a record written wrong, the fifth risk the added D2 entry names.
The kept row `UnreadTreeAnchorCommitsNone` drives another field.

### [MEDIUM] No test drives the clone's refusal of an invalid shortname

**Location:** `internal/fabriccore/cloneflow_test.go:151`

**Issue:** The base row `InvalidShortnameAheadOfADifferingRecord` was the only one that set `ShortnameErr`.
`WriteShortname` writes the value as given, so the stop is the only check a clone makes before the shortname is recorded on the board.
The `Loosened-Check` line for `TestCloneFlow` names only read-order rows and texts.

### [MEDIUM] The Loosened-Check lines name no measured cause

**Location:** `_lym/landing/summary.md:29`

**Issue:** The lines say which rows went and what remains, and none gives a measurement.
`9dd1a2bb8` dropped driver checks with no line, and the tests removed whole are named only in the change description.
D7 asks for the removals, and no figure on the branch names their cause, so this is for the parent to rule on.

### [LOW] Wiring's stop on an unresolved target has no row

**Location:** `internal/fabriccore/junctions_test.go:41`

**Issue:** `RemovalWithUnresolvedTargetStops` drives `JudgeJunctionRemoval`, the rule of another verb.
Without the stop in `JudgeJunction`, a `.lym` entry whose target does not resolve would be judged as one to adopt.
The added D2 entry judges a refusal once per verb.
The engine creates the target just before this check, so the state is rare.

### [LOW] The adopt stop checks only the records worktree

**Location:** `internal/fabriccore/add_test.go:239`

**Issue:** The row's code entry is prunable, so the stop comes from the records entry alone.
Deleting the loop over the code worktrees leaves the row passing, and the table that told the cases apart is gone.

### [LOW] The shared driver departs from the engine

**Location:** `internal/fabriccore/flowwalk_test.go:24`

**Issue:** The engine records a phase only once its read succeeded, and `walkFlow` records it either way.
A rule that takes the phase as proof of the read would pass here.
A refusal falls into the `default` case and looks like a clean end, where the old `walkAdd` failed.
No present row gives a wrong result, but the later part builds on this driver.

### [LOW] The change description overstates two covers

**Location:** `_lym/landing/summary.md:38`

**Issue:** No remaining test found by search drives `FilterHubReserved` with a reserved name, though the row names the wiring flows as its cover.
D7 lets the test go, so only the claim is wrong.
The unwire result lost its table, and no test asserts its `weft_content` or `git_exclude` value.

## Focus verdicts

1. **Refusals per verb:** gaps in clone (F3), reconcile (F2), wiring (F5) and adopt (F6).
   The three rows of `1eabf51a1` call the refusal rules themselves.
   The parent refusals keep their rows, with the risk named in the change description.
2. **Records and run state:** F2 and F3.
   No such loss was found in the records layout, correspondence, trailer, warp binding, origin record, exclude, health or pair-push tests.
3. **Large deletions:** apart from F2 and F5, no removed test was found that alone guards a risk.
   The rules on D7's list keep their tables.
4. **Read order:** F1.
   `walkAdd` still fails on a read ahead of its lock, and the clone keeps its two rows for reads ahead of a reset.
5. **Shared driver:** outcomes and rereads behave as before; F1 and F7 are the differences that matter.
6. **Scope and commit messages:** nothing belonging to C2 or C3 is trimmed; F4 covers the trailers.
7. **Leftovers:** none found outside dated measurement data under `docs/research/speed`.

## Rejected

- The `SettleGonePair` loop in `teardownjob_test.go` still walks by hand: its table belongs to the later part, which is the one meant to use the driver there.
- The verdict column of the refusal rows in `checkout_test.go` is not compared: the comment on `flowEndRow` says the column is set only where the flow ends.
- `TestCheckoutFlow` keeps one failed read of five: D7 cuts checkout to a row per outcome, and `AFailedReadSwitchesNothing` is that row.
- `TestCodeTipSettle` lost its failed rewind row: `FailedCommit` gives the same outcome.
- `TestTakeoverSlugs` still stands although D7 lists it as going: takeover belongs to a later part.
- `RecordsHasOrigin` is read by nothing: that was so before the diff, and D9 does not name it.
- The `Loosened-Check` line for `TestLiveWorktreeOnBranch` counts five rows where six went: a pushed commit message cannot be amended, and the count changes no check.
