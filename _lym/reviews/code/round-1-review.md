---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/runshub_helper_test.go:30
    summary: Runs hub templates are hubforge.Registration values built lazily into a map on first use, where PATTERN-test-isolation requires a registered template to be a package-level hubforge.Registration
    fix: "In internal/loomcli/runshub_helper_test.go, replace the mutex-guarded lazy map and its on-demand construction in runsHubRegistration with a package-level map built at package initialisation, e.g. `var runsHubRegistrations = func() map[runsHubKey]*hubforge.Registration { ... }()`. Fill it from one explicit list of the start states (slug list, worked flag) that the package's newRunsFixture and newQueueHub calls use, each built with the same Key and Build as today. Have runsHubRegistration only look the key up and fail the test (take the testing.TB as a parameter) naming the missing start state and the list to add it to. Drop runsHubRegistrationsMu. Unverified: the complete set of start states; the fixer must grep every newRunsFixture and newQueueHub call in internal/loomcli, including the leave-out batch's 13-slug list, to build the list."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-tests
    location: internal/loomcli/finalize_queue_integration_test.go:1185
    summary: Deleting ABatchOfTwoRunsNamesEachRunsOwnChainCommit and EachRunRecordsItsOwnLandingCommit drops the only assertions that a batch's last member, whose commit is the chain's tip, records, lands and keeps in its tracked index row its own commit; the goal says to keep tests guarding corrupted state, and no Loosened-Check trailer names the removal
    fix: "In TestFinalizeQueue_LandsABatch/ThreeRunsLandWithOneGateRunOverTheDetachedChainCommitAndEachRecordsItsOwn, read `third := q.rev(\"HEAD\")` next to `first, second` (before any member call). After the member two's requireDone, build `last := q.deps(\"three\", true, \"true\")`, wrap it with recordLandings, run q.requireDone(last), and assert that its recorded and landed lists both equal []string{third}. Then add `q.requireRow(\"three\", q.wantRow(\"three\", third))`. Drop the first bullet of _lym/landing/summary.md's Behaviours no longer reached section, which this restores. Unverified: that the new assertions fail once the tip member's recorded commit or index row is wrong."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/landingshed/finalize_batch.go:366
    summary: The goal's point that a rule whose corners need tests moves into a pure function or table tested at tier 0 is not built; the change description defers moving the batch take, judge and bisect rules out of landingshed on the writer's own call, and no recorded decision licenses the deferral
    fix: "Two choices for the run's parent. Accept the deferral and file the landingshed pure-core move as its own task. Or build it here: move judgeMember's ordered checks (fixer change, reconcile entry states and fast-forward branch, parent owner, land blockers, owned elsewhere, GitHub on disk, pull-request decision) into a pure function over a snapshot of those reads in internal/landingshed, with tier 0 table rows per cause, and keep the loomcli batch as the one flow test. Building it needs the leave-out causes' per-cause rows to be specified, which the change description does not name."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:5
    summary: "The opening claims every scenario the old tests covered is still checked, while the same description's Behaviours no longer reached section lists two scenarios no longer checked"
    fix: "In _lym/landing/summary.md, change the opening paragraph's last sentence from \"with every scenario the old tests covered still checked\" to state that the scenarios are still checked except those listed under Behaviours no longer reached. If F2's fix restores the last member's row, that section keeps only the single-cause bullet, and the sentence names that one exception."
---

### [BLOCKING] Runs hub registrations are not package-level values

**Location:** `internal/loomcli/runshub_helper_test.go:30`

**Issue:** `pattern/PATTERN-test-isolation.md:234-235` states that a start state outside the closed shape set "is a registered template: a package-level `hubforge.Registration` of a key, a base shape and a build function".
`internal/hubforge/template.go:62` says the same: "a test package declares once, as a package-level value".
The diff instead builds each `Registration` on first use inside `runsHubRegistration`, into `runsHubRegistrations`, a mutex-guarded map keyed by slug list and worked flag.
Behaviour holds today: each key keeps one stable pointer, so hubforge's address check passes, and a failed build fails every later copier through `slot.failed`.
The constraint is stated in the entry's background, though, and a listed constraint's violation is blocking whether or not the code works.
No `Pattern-Departure:` trailer or declared change covers it.

### [MEDIUM] The chain-tip member's landing and index row are no longer asserted

**Location:** `internal/loomcli/finalize_queue_integration_test.go:1185`

**Issue:** The deleted `ABatchOfTwoRunsNamesEachRunsOwnChainCommit` asserted `requireRow("two", wantRow("two", rev("HEAD")))`.
The deleted `EachRunRecordsItsOwnLandingCommit` asserted that the member at `HEAD` recorded and landed its own commit.
In both, that member was the run whose commit is the chain's tip.
The merged three-run subtest asserts only the leader (`HEAD~2`) and the middle member (`HEAD~1`).
No test in `internal/loomcli` or `internal/landingshed` covers the tip member now.
The index row is a tracked run record (`PATTERN-run-records`), so a tip member's wrong row is a corrupted record.
The decision record's goal says "Keep any test that guards against data loss or corrupted state".
The change description lists the gap, but listing it neither licenses the removal nor stands in for a `Loosened-Check:` trailer.

### [MEDIUM] Pure-core move of the corner rules is deferred without a ruling

**Location:** `internal/landingshed/finalize_batch.go:366`

**Issue:** The goal asks that "A rule whose corners need tests moves into a pure function or table, tested by rows at tier 0, where it does not already live in such a part."
The diff moves no rule.
Instead it folds the per-cause leave-out tests into one batch, which no longer shows which cause left a member out.
The change description's third design decision defers the `landingshed` pure-core move to a change of its own.
That deferral is the writer's call: the record holds no `Added after Discussion` entry for it, so the parent must rule.

### [LOW] Change description's opening overclaims coverage

**Location:** `_lym/landing/summary.md:5`

**Issue:** The opening says the cut comes "with every scenario the old tests covered still checked".
The same description's "Behaviours no longer reached" section lists the last batch member's index row and the single-cause leave-out as no longer checked.

## Rejected

- Per-cause isolation of the leave-out batch (code-tests NIT): no cause masks another. `judgeMember` judges every prefix member in one pass, foreign's owner flip is restored inside its own read, and `OwnedElsewhere` pulls origin first, so elsewhere's verdict is unaffected. The leftover loss is the change description's own listed gap, and F3 carries the rule-placement side.
- The affected-set lens's missing-`Loosened-Check:` finding is the same defect as F2 and is merged into it; restoring the assertions removes the need for a trailer.
