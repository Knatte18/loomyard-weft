---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:70
    summary: "D2's sheddriver bullet sends the wake-stamp cases of TestGoDriver_Settle to rows of the repair-count and last-re-step functions, but the wake-restart rule lives inline in the driver's facts step in internal/sheddriver/drive.go:782-786, so no pure function holds it and the cut leaves a run-state rule with no row"
    fix: "In D2's `sheddriver` bullet, replace \"and the functions that compute its facts, such as the repair count and the last re-step, for the wake-stamp and repair-count cases.\" with \"and `sheddriver.repairCount` for the repair-count cases. The wake-restart decision, now inline in the driver's facts step in `internal/sheddriver/drive.go`, moves into a pure function in a new production file of `internal/sheddriver`, staged as D2 says: a counted stop whose completed-wake stamp is at least `wakeRestartGap` past `sheddriver.lastRestepAt` restarts the repair count, and a failing stamp read leaves the count. The `CompletedWake` read stays in the facts step, on its branch where the repair count is above 0, and the function takes the count, the stamp, whether one was found, the read's error and the last re-step. Its `tier0` table holds the eleven-minute, five-minute, second-crash and failing-read cases of `TestGoDriver_Settle`.\""
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:114
    summary: "D4's sheddriver flow and its criterion ask for a nil row per optional closure on Deps pinning the stop meeting the later rows unchanged, as PATTERN-shed-driver states, but that pattern excepts Wait, whose nil value removes no row and waits on the real clock (internal/sheddriver/drivewait.go:112), so the row either pins nothing or waits out a production duration in tier0"
    fix: "In D4's `sheddriver` bullet, replace \"with one row per optional group or closure on `Deps` that the driver wires today, the nil `CommitRecords` included,\" with \"with one row per optional group or closure on `Deps` that the driver wires today, `Wait` excepted, the nil `CommitRecords` included,\". In the D4 acceptance criterion, replace \"a nil row per optional group or closure on `Deps` that the driver wires, `CommitRecords` included.\" with \"a nil row per optional group or closure on `Deps` that the driver wires, `Wait` excepted and `CommitRecords` included.\""
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:interactions
    carries: F3
    location: _lym/discussion/decision-record.md:112
    summary: "D4's sheddriver flow table asserts settle records and what a hand-back leaves on disk, but names no seam-call order and none of the loop shapes decideDrive does not decide: the hand-over's notice, lock release and spawn order and a failed spawn's park marker (drive_test.go:745, :760), the network wait record and a goto during it (:375-393), and the pause hold (:731-738); D5 then deletes those cases as past their branch row"
    fix: "In D4's `sheddriver` bullet, replace \"one loop flow table over its rig through a re-step, a tackler call, an arbiter call and a hand-back,\" with \"one loop flow table over its rig through a re-step, a tackler call, an arbiter call, a hand-back, a network-failure wait under its wait record, a pause hold, and a hand-over to a newer build with a failed successor spawn among its rows, asserting the seam calls in order, the hand-over's notice, lock release and spawn order,\". In the D4 acceptance criterion, after \"the `sheddriver` flow holds\", add \"rows for the wait record, the pause hold and the hand-over order, and\"."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:existing-paths
    carries: F4
    location: _lym/discussion/decision-record.md:99
    summary: "D4 places in tier1 only the red-first hold and the final on the held tree and sends the per-label, record and exit-code cases to tier0, leaving the two merge-base diff cases (redfirstgate_test.go:82, :90) in neither group; they are the only tests that drive the ChangedPaths read in exempt() (redfirstgate.go:212), since the hold test passes no merge base (redfirstgate_test.go:374)"
    fix: "In D4's `loomshed` `tier1` sentence, replace \"the hold that runs nothing until a commit or the record lands and the final on the held tree;\" with \"the hold that runs nothing until a commit or the record lands, the final on the held tree, and the two diff cases that read the changed paths from the merge base, a prose-only diff that passes and a code-beside-prose diff that runs the check;\"."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    carries: F5
    location: _lym/discussion/decision-record.md:167
    summary: "D7 copies the before rows into the change description right after the before call, but the Describe row writes _lym/landing/summary.md as the run's last content-producing step, so no change description exists then and the before rows are lost once package_costs keeps only newer rows; and the after call can be carried, whose record holds no costs, leaving D6 no after figure"
    fix: "In D7, replace \"Right after that call the run copies each package's before row, its `tier1` git calls, processes and measured time, into the change description's figures,\" with \"Right after that call the run writes each package's before row, its `tier1` git calls, processes and measured time, beside its test lines and top-level test count, into the run's tracked file `_lym/landing/test-cut-figures.md` (new) and commits it, and the `Describe` writer copies those rows into the change description,\". Replace \"The after figures come from the run's own last whole-package `tier1` call over them.\" with \"The before call and the after figures' call, the run's own last whole-package `tier1` call over them, run with `lym gate test --no-carry`, so a tier whose last green run covers the unchanged tree still runs and records costs.\" In the Notes bullet, replace \"records the before rows as D7 says\" with \"writes the before rows into `_lym/landing/test-cut-figures.md` (new) as D7 says\". Unverified: whether the `Describe` row's brief reads files under `_lym/landing/` beyond the decision record; this review read only `loom-final-summary-spec.md`, which names `_lym/landing/summary.md` as Describe's output."
prior:
  - id: F1
    status: resolved
    answer: "D2 now stages a rule whose reads run on some branches or after an effect, keeps the LiveRed, Bounces, previous-round and post-retire reads on their branches, and the Review: D2 criterion checks the hard-cap retire path and the replay of an escalated round; every lens walked the Bouncer settle path and found the order kept."
  - id: F2
    status: resolved
  - id: F3
    status: open
  - id: F4
    status: open
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: "D6 now states 0 after for a package left with no tier1 test. The edit left line 155 opening with a lowercase \"and a CPU time\" after a full stop, a fragment the fixer may join to the sentence before it."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
---

### [BLOCKING] The wake-restart rule has no pure function to become rows of

**Location:** `_lym/discussion/decision-record.md:70`

**Issue:** D2's `sheddriver` bullet, rewritten by the round-1 F3 fix, says the wake-stamp cases become rows of "the functions that compute its facts, such as the repair count and the last re-step".
`repairCount` and `lastRestepAt` in `internal/sheddriver/driverules.go:271-292` only count and date settle records.
The decision is inline in `internal/sheddriver/drive.go:780-786`: the `CompletedWake` seam is read only when the repair count is above 0, a stamp at least `wakeRestartGap` past the last re-step resets the count, and a failing read leaves it.
That decision picks a re-step over the tackler at the repair cap, which is run state.
Rows of the two named functions cannot reach the eleven-minute, five-minute, second-crash or failing-read cases (`internal/sheddriver/drive_test.go:408-443`), and D5 deletes those cases as past their rule's branch rows, so the rule ends untested, against the entry's done-when.
Four lenses found it; existing-paths and walkthrough raised it at BLOCKING.

### [BLOCKING] A nil-Wait row contradicts PATTERN-shed-driver

**Location:** `_lym/discussion/decision-record.md:114`

**Issue:** D4 asks for a nil row per optional group or closure on `Deps`, each pinning the stop meeting the later rows unchanged, "as `PATTERN-shed-driver` states".
`pattern/PATTERN-shed-driver.md` excepts `Wait`: a nil `Wait` removes no row, and the driver waits on the real clock (`internal/sheddriver/drivewait.go:112`, a timer starting at 15 seconds).
A nil-`Wait` row on a network failure waits out a production duration in `tier0`, which `PATTERN-test-speed` forbids; on any other stop it pins nothing.
The D4 criterion repeats the claim.

### [MEDIUM] The sheddriver flow leaves the loop's own shapes and seam order unasserted

**Location:** `_lym/discussion/decision-record.md:112`

**Issue:** Carries round-1 F3's seam-order part, which the fix did not apply.
`decideDrive` returns an action, a rule, and the friction, sync and wait marks (`internal/sheddriver/driverules.go:295-361`).
The hand-over's notice, lock release and spawn order, the park marker a failed spawn leaves, the network wait record and a goto made during the wait, and the pause hold are decided in the loop.
`TestGoDriver_Settle` pins them through `wantCalls`, `wantOrder` and `wantStepWaits`.
D4's flow table names only a re-step, a tackler call, an arbiter call and a hand-back, so these cases have no row or flow after D5's deletions.

### [MEDIUM] Two red-first diff cases sit in neither tier

**Location:** `_lym/discussion/decision-record.md:99`

**Issue:** Carries round-1 F4: the fix drew a line, but the line leaves two cases out.
`exempt()` reads the merge base and `gitrepo.ChangedPaths` before `gateslot.ProseOnly` (`internal/loomshed/redfirstgate.go:206-219`).
The hold test builds its gate with a nil merge base (`internal/loomshed/redfirstgate_test.go:374`), so it returns before that read.
The prose-only and code-beside-prose cases (`redfirstgate_test.go:82-97`) are the only tests that drive it, and the read decides whether a bug fix skips the red-first gate.
D4 names neither among the `tier1` cases, and they are neither per-label, record nor exit-code cases.

### [MEDIUM] D7's before figures have no place to survive until the change description exists

**Location:** `_lym/discussion/decision-record.md:167`

**Issue:** Carries round-1 F5: the copy step still loses the before rows.
`_bolt/_lym/specs/loom/loom-final-summary-spec.md` makes the `Describe` row, the run's last content-producing step, the writer of `_lym/landing/summary.md`.
A card right after the before call has no change description to copy into, and `package_costs` keeps only each package's newest row per tier (`internal/gatecli/report.go:328-332`), so the rows are gone by Describe's turn.
The after call has the matching gap: D7 says a carried tier's record holds no costs, and `lym gate test --help` documents `--no-carry` to run a tier "even where its last green run covers the unchanged tree", but D7 does not ask for it.

## Rejected

- Interactions F-a, D2's unstageable rule against D5's deletion of a test a D4 flow covers: a rule a kept flow covers stays tested, which is all D2 asks; and in an incremental round a new finding must be BLOCKING.
- Bound-breaker finding 3, the fallback row without `--slug` may come from another slug's tree: LOW, below the incremental round's bar; F5's `--no-carry` makes the before call run its tiers, which narrows the fallback to packages the Go test cache answered.
- Interactions F-f, the fragment D6 left at line 155: LOW, below the bar; noted in prior F6's answer.
- Interactions F-e, a carried after call: folded into F5, which carries round-1 F5's D7 figure procedure.
- Existing-paths F-EP2's BLOCKING severity: the finding is round-1 F4's open remainder, so it is carried at F4's MEDIUM.
