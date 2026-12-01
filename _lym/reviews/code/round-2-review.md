---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: decision
    location: internal/pairteardown/runread.go#NewRunListing
    summary: The Goal asks to reuse one repository handle per tick, but nothing builds that, so each read still calls gitrepo.New. The change description defers it as a measured follow-up, and the record has no Added after Discussion entry for that deferral.
    fix: "Two choices for the parent. First choice: accept the deferral, leave the code as it is, and file the handle reuse as a board note for a new task. Second choice: build it here. Open one repository handle per listing in NewRunListing and pass it to the fabric reads the runReader makes (taskBranchOnOrigin, childOnOrigin, parkedOnOrigin, codeTip, originParentHolds, localParentHolds). Unverified: whether those fabricengine functions accept a caller's handle today. I did not read them. If they do not, the second choice changes their signatures for every caller."
  - id: F2
    carries: F5
    severity: LOW
    class: decision
    location: _lym/landing/summary.md
    summary: The Goal says to profile first and split the cost. That step was skipped, and no commit or doc gives before or after figures for the narrowed tick.
    fix: "Two choices for the parent. First choice: accept the skipped profile and keep the description's reason in place. Second choice: measure one run listing on a hub before and after this branch, the way docs/research/hub-services-cpu-profile.md measured it (CPU-seconds and git process count), and add both figures to the design-decisions bullet in the change description."
prior:
  - id: F1
    status: resolved
    answer: internal/envconfig/config.go now exports ReservedPrefix, the only "LYM_" constant. callEnv in farmrun_integration_linux_test.go tests strings.HasPrefix(name, envconfig.ReservedPrefix), and lymVariablePrefix is gone.
  - id: F2
    status: resolved
    answer: When RunsOf leaves out a named run the last listing held, dropsHeldRun clears listingKept, so the next tick lists every run again. The subtest "a named run the read leaves out is listed again by the next tick" pins this.
  - id: F3
    status: resolved
    answer: The fullReads rows cover owesAll, a nil changed function, a held scheduling tick (adoptHolds) and a failed full Runs listing. A separate subtest covers a failed RunsOf. Removing any one of those conditions leaves a narrowed read that keeps b at Plan, and the row fails.
  - id: F4
    status: open
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: NewRunListing takes the entries map that DobbyRunsOf already read from geom.BoardDir, and its board function looks slugs up there. Each listing reads the board's entries once.
  - id: F7
    status: resolved
    answer: The board change is gathered from a fresh WatchChanges, and the test asserts it holds no slug. If take stopped clearing changedRuns, a would still be there and the assertion would fail.
  - id: F8
    status: resolved
    answer: The loop_test subtest "a tick after a watch change naming one run reads that run alone" passes a non-nil changed through Deps.Watch. It asserts that the second tick makes no full listing and makes one RunsOf read naming a.
  - id: F9
    status: resolved
    answer: The final comparison now uses literals. A done board entry must give BoardDone true and Released false, so the expected value does not come from runReader.read.
  - id: F10
    status: resolved
    answer: The subtest "a named run the last listing lacked joins the kept runs" names c, which the kept listing lacks, and asserts c is listed beside a and b.
  - id: F11
    status: resolved
    answer: The WatchChanges.All doc, the Deps.Watch doc and the doc.go paragraph now list the hibernate request. With board.json, the pause records and the runs directory, these are exactly the directories dobbyWatchDirs gives no slug.
---

### [MEDIUM] The Goal's per-tick repository handle reuse is not built and no record entry defers it

**Location:** `internal/pairteardown/runread.go#NewRunListing`
**Issue:** Carried from round 1's F4. The parent holds this finding, and the decision record still has no Added after Discussion entry that settles it. `NewRunListing` shares one reading of the board, the owners and the machine name, but each fabric read still opens its own go-git handle.

### [LOW] The Goal's "profile first" step was skipped without figures

**Location:** `_lym/landing/summary.md`
**Issue:** Carried from round 1's F5. The parent holds this finding, and no added entry settles it. The change description says why the profile was skipped, but no before or after figure backs the narrowing.

## Focus verdicts

- **The `"LYM_"` prefix constant.**
  `envconfig.ReservedPrefix` is the only declaration. The farm test references it, and grep finds no other `"LYM_"` constant in `internal/gatecli` or `internal/envconfig`.
- **A named run that a narrowed read leaves out.**
  The next non-probe tick lists it again: `dropsHeldRun` clears `listingKept`, and `listRuns` then calls `Runs`.
  For that one tick, `recordOwed` does drop the run's state entry, because the merged listing lacks the run.
  A full listing does the same thing today: `battencli` leaves out a run whose records do not read.
  So this is the base's behaviour, not something the branch adds, and it is not a defect of the diff.
- **Full-read conditions and the merge append.**
  Each condition has a row or subtest that fails once the condition is removed. I traced each one through `tick` and `listRuns`.
- **The loop wiring.**
  The new loop subtest covers it. With the `d.changed` assignment removed, `listRuns` falls back to `All` and calls `Runs` on the second tick, which fails the assertion.
- **Watch and listing tests.**
  Both are covered as the F7 and F9 entries above describe.
  `TestRunListing_ReadsEveryRunAgainstItsFirstBoltReading` has a done board entry and checks it against literals.
- **The All docs against `dobbyWatchDirs`.**
  They match. `dobbyWatchDirs` gives an empty slug to the runs root, the board directory, the pause record directory and the hibernate request directory. The `WatchChanges.All` doc and `doc.go` list those same four.

I ran `lym gate test ./internal/dobbyengine ./internal/beamcli`: 1151 passed, 0 failed, 39 skipped.

## Rejected

- In `_lym/landing/summary.md`, the Tests bullet says `TestRunListing_ReadsEveryRunAgainstItsFirstBoltReading` pins "that it reads what `ReadRun` reads". After the F9 fix the test no longer compares against `ReadRun`; it asserts a done entry's literal `BoardDone` and `Released`. The claim is stale. In an incremental round a new finding must be BLOCKING and sit in a file the changes file lists. This one is neither, so it is not raised. The writer may reword the bullet when the description is next touched.
- F7's round-1 summary also said a stuck `All` would pass. Its fix asked only for the slug assertion, and the test now has that. Pinning `All` being cleared would take a third change after the board write. That is a coverage gap below BLOCKING, so it is not raised this round.
