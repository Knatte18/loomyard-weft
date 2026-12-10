---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/landingshed/finalize.go:571
    summary: The dead-leader prune wait, the Backstop-then-Prune order of step 1b2a, gets no pure landingshed function with tier0 rows, though the Goal's Delivers and Exports name it, and the cut real-git phase that pinned the order leaves it untested.
    fix: "In internal/landingshed/finalize_queue.go (package landingshed), add a pure decision for the queue upkeep a lock holder runs before it acts on its own entry, for example an unexported `queueUpkeep` enum with `upkeepBackstop` and `upkeepPrune` and a `queueUpkeepOrder() []queueUpkeep` whose doc states why the backstop comes first: it gives a dead mover's landed runs their landed outcome, and the prune keeps only entries that hold an outcome. Have step 1b2a in `landUnderLock` (finalize.go:571-580) range over that order and call `fz.deps.Queue.Backstop(fz.deps.Backstop)` or `fz.deps.Queue.Prune()` per step, with the same error wrapping as now. Add a tier0 table test beside `TestDecideQueueAction_PicksWhatTheRunDoesWithItsEntry` in finalize_queue_test.go whose want is the literal order. finalize.go must stay at or under the 1711 lines its cmd/lym/filelength_test.go ratchet entry allows, so keep the step's net line count at zero or below. Unverified: that a shape over plain facts exists that is less contrived than an order list; if the fixer finds none, the remaining route is a parent ruling accepting the gap, which the fixer cannot make."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The change description says it carries D4 in full and the internal/landingshed part of D3, but D4's list of rules D3 extracts includes the prune wait, which the diff leaves unextracted.
    fix: "In the last paragraph of `## Design decisions` in _lym/landing/summary.md, make the D3 and D4 claims match the diff once F1 is settled: if F1 extracts the prune order, add it to the `internal/landingshed` bullet of `## What changes` and to the Design decisions text in place of the paragraph that says the prune wait gets no new function; otherwise drop `in full` after D4 and name the prune wait as not carried."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/runshub_helper_test.go:23
    summary: The runsHubStartStates doc still says it lists every start state a landing test copies, but the four queue flow templates reach CopyRegistered through newRegisteredRunsFixture and never through that list.
    fix: "Change the doc line at runshub_helper_test.go:23 to `// runsHubStartStates lists every start state newRunsFixture copies; add a new one here.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/landingshed/finalize.go:1101
    summary: The shortened pushParent doc comment dropped that a nil LandLocally or PushSkipped records no landing, so beside the line saying it records landed through Deps.LandLocally it reads as if a skipped push still records one.
    fix: "Replace finalize.go:1101 with two comment lines, the first reading With no `Deps.LandLocally` or under `Deps.PushSkipped` it records no landing and commits the run's records; and the second reading the latter also writes `done`. Keep finalize.go at or under its 1711-line ratchet entry by joining lines 1097 and 1098 into one sentence, such as `// landed is the parent's head right after the parent-side merge, the run's own landing commit on a pass whose merge commits.`, each comment line under 120 characters of text."
---

### [BLOCKING] The dead-leader prune wait is not extracted

**Location:** `internal/landingshed/finalize.go:571`

**Issue:** The board entry's Delivers asks for "pure functions in internal/landingshed for the four D3 rules D4 names, with tier0 table rows, called by the code they came from".
Its Exports names "the dead-leader prune wait", called by "step 1b2a in finalize.go".
The diff extracts only `mayBuildChain` and `decideHandOff`.
Step 1b2a still calls `Queue.Backstop` and then `Queue.Prune` inline (`finalize.go:573-580`).
The record has no `Added after Discussion` entry and no ruling that exempts this rule.
The Takes text's keep-in-place clause covers only the held, rewritten and dropped classification.
The change description's design decision says the halves are pinned in `internal/landingqueue`: `TestStore_Backstop`, and the `PruneRemovesOnlyADeadOwnerWithoutOutcome` row of `queue_test.go:190`.
It also says the order "stays unproven".
D4's accepted loss gives up the real-git proof of the D3 rules only because D3 extracts them.
The cut phase `AMoveWhoseLeaderDiedGetsItsLandingsBeforeAnyEntryIsPruned` was the one test of this order, so swapping the two calls now fails no test.

### [LOW] The change description overstates which decisions it carries

**Location:** `_lym/landing/summary.md`

**Issue:** It says "it carries D2 and D4 in full, the `internal/landingshed` part of D3".
D4 lists the prune wait among the rules D3 extracts, and the diff leaves that rule where it was (F1).

### [LOW] The runsHubStartStates doc no longer lists every landing-test start state

**Location:** `internal/loomcli/runshub_helper_test.go:23`

**Issue:** The doc reads "lists every start state a landing test copies; add a new one here".
The four queue flows now copy `loneTemplate`, `batchTemplate`, `bisectTemplate` and `indexRowTemplate` through `newRegisteredRunsFixture`, which bypasses that list, so the doc's claim is false.

### [LOW] The pushParent doc comment dropped the "records no landing" fact

**Location:** `internal/landingshed/finalize.go:1101`

**Issue:** The old lines said that a nil `Deps.LandLocally`, and `Deps.PushSkipped`, each record no landing.
The new line says only that either one commits the run's records.
Three lines earlier the comment still says "It records landed as the landing's tip through `Deps.LandLocally`".
A reader of the new text can no longer tell that a hub with pushes skipped but `LandLocally` wired records no landing, which is the rule `decideHandOff` exists to hold.

## Rejected

- `landPrefix` passing a literal `true` as `ledgerWired` (`finalize_batch.go:945`): no defect. The old guard was `!PushSkipped` alone, and a batch runs only with `MemberDeps` set, which `deps.go:245` says fills `WriteLedgerLanding`. So the literal keeps the behaviour and hides no case.
- `decideHandOff` and `mayBuildChain` against the old conditions: both are equivalent on every input (`!(wired && !skipped)` is `skipped || !wired`; `builds <= BatchSize()` is unchanged). Their tier0 rows assert literal expected values and are not computed by the code under test.
- Commit fedf11554, which pushes the parent at each step's start: this is no workaround. The removed `addWorked` pushed the parent before each phase's runs. Now that runs come from the template, the push moved to the step start, and no step's claim depends on an unpushed earlier landing.
- The held, rewritten and dropped classification left in `decideQueueAction`: the Takes text licenses it. `TestDecideQueueAction_PicksWhatTheRunDoesWithItsEntry` holds the held, rewritten (`LandedRunWhoseCommitTheParentHoldsIsHeld`) and dropped rows.
- The given-up phases in the change description: each tier0 test or row the description names exists, in `finalize_batch_test.go`, `finalize_queue_test.go`, `finalize_join_test.go` and `landingqueue/queue_test.go`. The kept steps' assertions are as strict as before or stricter; the non-squash step now pins the second parent.
- The figures: the preamble and README entry change only the outcome text. Their figures agree with the change description: 32,424 to 16,063, the 21,546 to 3,543 queue share, about 1,940 for the templates, 2.3 to 3.4 s per flow and 14.7 s for the package. Each flow is within the 6 s bound.
