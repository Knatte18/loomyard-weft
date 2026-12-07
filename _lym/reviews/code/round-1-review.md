---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/loomcli/finalize_queue_integration_test.go:734
    summary: The diff builds none of the methods the entry names for the cut; it splits five flows into ten top-level tests, each over its own hub copy, which runs against sharing one rig and keeping only a few broad tests, and no added entry accepts that or accepts the decision move as already done.
    fix: "Leave the code in place and defer to the run's parent, who picks one of two choices. (a) Accept the departure: the earlier cut 7a25dac71 already moved the queued-Finalize and parent-push decisions into I/O-free code with tier0 rows, as its commit message lists, and splitting the flows over hubforge copies stands in for one shared rig. (b) Build what the entry asks: have the split flow pairs share one rig instead of a hub copy each, and move any decision a tier1 phase still drives through a live hub into tier0 rows. The record needs that ruling because the entry's Work bullet names these methods and the record has no Added after Discussion entry."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Measurements"
    summary: The entry's first Work bullet asks where each tier1 test spends its time, rig setup against the run itself; the change description gives only each call's slowest test and two scenarios' times, with no per-test setup and run split.
    fix: "In the change description's ## Measurements section, add a table of the after side's top-level tests in internal/loomcli at tier1. Give each test's total time and its rig setup time, which is the top-level time minus the summed times of its subtests, from the -v output of `lym gate test --wait --no-carry --host local --tier 1 ./internal/loomcli -- -count=1 -v` run on the branch. Use the same figures to back or replace the Design decisions claim that one more hub copy takes well under a second. Add the base side's split only from the -v output of the base calls already taken; whether those logs are still on hand is unverified."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: "_lym/landing/summary.md#Measurements"
    summary: "The package-level cut is not shown: base took 41.1 and 25.9 s and after 20.9 and 40.8 s at loads of 17.9 to 28.8, and the description itself says the spread within each side is wider than the cut."
    fix: "Defer to the run's parent, who picks one of two choices. (a) Accept the measurements as they stand, with the per-scenario evidence that the refused-push scenarios fell from 7.3 s to 0.4 to 1.8 s. (b) Take two base calls at 239b08d26 and two after calls at this branch's final commit, back to back, with the command the entry names, at a load where the spread within each side is below the cut, and put them in the table. Choice (b) needs a build of the merge base, which the fixer cannot make."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Measurements"
    summary: "The description says the slowest test bounds the package's time once the cores are free, but no figure supports it: the after calls' slowest test was 9.1 and 21.8 s, and the package took 20.9 and 40.8 s."
    fix: "In the ## Measurements section, delete the clause \"which bounds the package's time once the cores are free\" from the sentence that opens \"What the change does cut shows in the slowest test\", so the sentence keeps only the before and after figures of TestParentPush_PlainRunsOnThePrime."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/parentpush_integration_test.go:228
    summary: The parent-push fixture swaps every target's done write for its own BoardDoneWrite(f.h.Path, no-op), so no test drives the production wiring BoardDoneWrite(hubPath, nil) in runpusher's parentSeams any more, and a wrong hub path there would pass every test.
    fix: "Swap the done write only while the board's origin refuses pushes. Add a bool field to parentFixture that makeBoardOriginRefusePushes sets, and in parentFixture.deps replace deps.Parent.DoneWrite with runpusher.BoardDoneWrite(f.h.Path, func(time.Duration) {}) only when that field is set, so every other step runs the production done write from parentSeams. Unverified: whether the steps after the refusing one still need the swap, which depends on whether the pre-receive hook stays installed for them."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: "The blast radius names landing alone, but the diff also changes boardengine.OpenHub, which beam, config, fabric remove and Slack wiring open the board through, and runpusher's done write to the board."
    fix: "In the ## Merge danger section, change the **Blast radius:** line to \"**Blast radius:** hub\"."
---

### [MEDIUM] The cut takes none of the entry's named methods

**Location:** `internal/loomcli/finalize_queue_integration_test.go:734`, with the other split flows at `finalize_queue_batch_test.go:195`, `:444`, `finalize_queue_bisect_test.go:186` and `finalize_queue_landing_test.go:99`.

**Issue:** The entry asks to cut the time as `internal/fabricengine` was cut: move decisions into tier0 rows, share one rig across the tests that need one, and keep only a few broad live tests.
The diff removes two production waits and splits five flows into ten top-level tests, each calling `newQueueHub`, which copies a hub of its own.
That adds rigs and live tests instead of sharing or merging them.
The change description's claim that the decisions were already moved holds for the decisions `7a25dac71`'s message lists.
Still, the record carries no entry accepting either departure, so the call is the parent's.

### [MEDIUM] No per-test split of rig setup against run

**Location:** `_lym/landing/summary.md`, `## Measurements`.

**Issue:** The entry's first Work bullet asks for each test's time split into rig setup and the run itself.
The description names only the slowest top-level test of each call and the time of two scenarios.
Its claim that one more hub copy takes well under a second rests on no figure.

### [LOW] The package-level cut is not shown

**Location:** `_lym/landing/summary.md`, `## Measurements`.

**Issue:** Measured under load swings of 15 to 34, the after calls, at 20.9 and 40.8 s, overlap the base calls, at 41.1 and 25.9 s.
The description says so honestly, and neither after call meets 15 s.
Showing the cut needs fresh base calls, which the fixer cannot take, so the parent rules.

### [LOW] An unsupported bound claim

**Location:** `_lym/landing/summary.md`, `## Measurements`.

**Issue:** The claim that the slowest test bounds the package's time once the cores are free has no figure behind it.
The after calls' package times are about twice their slowest test.

### [LOW] The production done-write wiring is no longer driven

**Location:** `internal/loomcli/parentpush_integration_test.go:228`.

**Issue:** Before the diff, the parent-push flow ran the `parentSeams` done write itself.
It now runs a done write the fixture builds, so the production wiring in `internal/runpusher/parentseams.go:303` is only constructed.
The function itself is the same, so only a wrong argument in that wiring goes uncaught.

### [LOW] The blast radius names less than the diff touches

**Location:** `_lym/landing/summary.md`, `## Merge danger`.

**Issue:** `boardengine.OpenHub` now loads through `HubConfig`.
Its production callers in `beamcli`, `configcli` and `fabriccli` share that path, as does runpusher's board done write.
The refactor keeps the behaviour unchanged, but what it can break reaches past landing.
The `two-way` door holds: the diff changes no record format or config meaning and deletes nothing.

## Rejected

- The code-scope lens raised the move of decisions into tier0 rows as a separate decision finding. It is merged into F1, since the parent rules on both methods in one call.
- The code-scope lens and the code-tests lens's points on the split flows' phases were checked: on a fresh hub `clearQueue` acts on an empty queue, and the spent phase's added `addWorked("fourth")` gives the member the removed phase used to leave. No phase passes vacuously, and the code-correctness lens agrees.

## Notes

- `lym board get` answered `json payload required`, so the entry was read from the decision record's `## Goal`, which quotes it whole.
- Every focus entry was driven:
  - The split flows' headers and doc comments match the phases each flow now holds, including the stated `PATTERN-test-stand-ins` exceptions.
  - Production keeps the one-second poll floor and the real push backoff.
  - No phase relies on the floor for what it asserts.
  - No doc the repository requires for these seams goes stale.
