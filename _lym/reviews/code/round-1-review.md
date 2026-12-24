---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/landinghold.go:24
    summary: "An absent board.json reads as a board on which nothing holds the landing, so a held run lands"
    fix: "In the Actions closure of landingHoldDeps, right after the ReadTasks error check, return an error when len(tasks) == 0, such as fmt.Errorf(\"the board at %s holds no entry, so it cannot tell what holds the landing\", boardDir), with the board directory kept in a local variable. waitForHold and stopForHold already treat an error as a hold that is read again. Leave Store.Load and ReadTasks as they are, since their other callers rely on an absent file reading as an empty board. In internal/loomcli/landingdeps_markdone_test.go, extend the end of the onBoard case of TestLandingDeps_MarkTaskDone: after the garbled-board assertion, remove the board file with os.Remove and assert that deps.Hold.Actions() returns an error. Unverified: whether a higher-tier test lands a run on a hub whose board holds no entry at all; such a test then needs its task filed."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/loomcli/finalize_queue_batch_test.go#aBatchLandsItsRuns
    summary: "No test catches a batch that lands a held member: memberStands is tested with held set by hand, and nothing covers the read in batchMember.stands or the leader's own check in landPrefix"
    fix: "Extend the phase in aBatchLandsItsRuns and add no top-level test. After the two q.join calls, also join the run waiting. Wrap deps.MemberDeps so that, for the pair path q.h.PairCodeWorktree(\"waiting\"), the returned landingshed.Deps has Hold.Actions answering []string{\"A1\"}, nil, and every other pair passes through. After q.requireDone(deps), assert q.requireOutcome(\"waiting\", \"\") and that landingsByRun holds no landing of waiting, then remove its entry with q.store.Remove(\"waiting\") so the later phases that use that run start as before. For the leader's check in landPrefix, set the leader's own deps.Hold in the same phase: Actions starts to answer an action once deps.CommitParentRecords, wrapped to pass its call on, has run, and stops once deps.Gather.Sleep, replaced by a function that returns nil, is called; ShowStatus returns nil. Assert that the sleep ran once and that the parent lock was free during it. Unverified: how many lines the gate record then holds, since the second pass may gate again or reuse the first result, so set that expectation from a run of `lym gate test ./internal/loomcli --tier 1`. Unverified too: that each new assertion fails once the check it covers is removed; try both removals."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/loom-status-spec.md:181
    summary: "The loom status spec describes neither the held-landing wait in the waiting key nor that pause_after ends that wait"
    fix: "In the section on the waiting key, let item 2 cover both waits of the one record: a parent lock wait or a wait for a held landing, read from the record a landing row writes while it waits. Beside the parent lock rendering at line 198, add that a held landing renders `<producer>: the landing is held by <holder> <elapsed>`, where the holder is the action's handle or an unreadable board. In the pause_after bullet at line 101, name the row that waits for the parent lock or for a held landing as the exception. At line 115, say that a halt that ends either wait clears pause_after_by with pause_after."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/actionhold.go:51
    summary: "A change of an action's script that adds no hold is refused when the new script lacks holds_landings, while D2 and D7 refuse only a write that adds to holds"
    fix: "Leave the code in place and defer to the run's parent, who picks one of two. Accept the extra refusal, which stops an action from holding a task under one script and then switching to a script that may hold none. Or build D7 to the letter: in checkAddedHolds return nil whenever len(added) == 0, drop the doc comment's last sentence, and delete the row \"a holding action takes no script without holds_landings\" in internal/boardengine/action_test.go."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_hold.go:130
    summary: "A run whose queue entry had no outcome when the hold wait began keeps the failed outcome the wait gave it, so it lands alone and never in a batch after the hold ends"
    fix: "Undo the outcome when the wait ends because nothing holds the landing any more. Add to internal/landingqueue/queue.go a method beside SetLanded, such as ClearFailed(slug string) error, that uses the store's update helper and clears Outcome and Commit only while Outcome is OutcomeFailed, so a landed outcome a leader wrote meanwhile stays. In waitForHold, when Queue is set, read the entry before keepOutOfBatches and remember whether it was found with an empty outcome. At the return taken when a new read finds no hold, call ClearFailed for such an entry, and end the call through fail on an error. Do not remove the entry instead: a leader already past its member check calls SetLanded, which errors on an absent entry."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_batch.go:71
    summary: "A failed board read leaves a queued run out of the batch with no log line, unlike the pause read and the task head read beside it"
    fix: "In batchMember.stands, keep the read in a variable, hold := m.deps.Hold.read(). When hold.unread is not nil, log a logger.Warn that says the board did not read, so the batch leaves the queued run out, with the keys producer, slug and cause as the pause read above it does. Then set facts.held = hold.stands()."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/replay.go:749
    summary: "A replay that refuses an action over a slug in its holds says the action depends on that slug"
    fix: "At lines 749 and 863, change the message from `depends on %q, whose own change was refused` to `names %q in depends_on or holds, whose own change was refused`. Unverified: whether a test asserts the old text; search internal for the phrase `whose own change was refused` and update any that does."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/cli.go:479
    summary: "The help of lym loom pause does not say that --after Finalize also ends a wait for a held landing"
    fix: "Rewrite the paragraph to: --after naming a row that waits for the parent lock, or for an action that holds the run's landing, also ends that wait mid-row, halting the run at the row. Ending the wait clears the condition, so \"lym loom resume\" re-runs the row, which waits again."
---

The diff builds the goal points of the board entry.
Each path that moves the parent for a task, alone or as a batch, and the merge of a pull request, reads the holds under the parent lock before it acts.
The landing of a beam whose work is already upstream reads none, and needs none, since `holds` takes only tasks.
The declared `PATTERN-landing` change landed with its text.

I ran `lym gate test` over the seven changed packages `landingshed`, `boardengine`, `battencli`, `loomcli`, `dobbyengine`, `actionconfig` and `actionengine`.
It ran tier0 alone: 6096 passed, 53 were skipped and none failed.
The rest of this review comes from reading the code.

### [MEDIUM] An absent board file lets a held run land

**Location:** `internal/loomcli/landinghold.go:24`

**Issue:** D7 says that a failed read of the board "never lets the run through".
`Store.Load` returns no error and no entries when `board.json` is absent (`internal/boardengine/store.go`, the `fileExists` check).
`Actions` then answers no handles, so both the wait and the read under the lock pass.
The check for the file is made before any lock is taken, and `ReadTasks` takes no board write lock, under which a pull changes the checkout.
I did not establish whether a pull ever leaves the file absent for a moment, so the certain case is a missing or removed file.

### [MEDIUM] No test catches a batch that lands a held run

**Location:** `internal/loomcli/finalize_queue_batch_test.go#aBatchLandsItsRuns`

**Issue:** The row `LandingHeld` in `internal/landingshed/finalize_batch_test.go` sets `held` itself and calls `memberStands`.
If the line in `batchMember.stands` that reads the hold were deleted, that row would still pass.
The same goes for the `stopForHold` call in `landPrefix`: `finalize_hold_test.go` drives only runs that land alone.
Landing a held task is the failure this change exists to prevent, and D7 names the batch case.

### [MEDIUM] The loom status spec lacks the held-landing wait

**Location:** `contracts/specs/loom-status-spec.md:181`

**Issue:** The spec says the record is written while a landing row "waits for the parent lock" and gives one rendering for it.
`parentLockWaiting` in `internal/loomcli/reviewstatus.go` now also prints that the landing is held.
The spec also names the parent lock wait as the "one exception" in which `pause_after` ends a row early, while `waitForHold` now ends on it too.

### [LOW] A change of script is refused beyond what D7 asks

**Location:** `internal/boardengine/actionhold.go:51`

**Issue:** D2 and D7 refuse a write that adds a slug, and D7 adds: "Slugs already on the list are not checked again."
`checkAddedHolds` also judges the script for the slugs already held when the write changes `script`.
The refusal closes a way around the config key, so it may well be wanted, but the entry does not ask for it.

### [LOW] A held run can lose its place in batches

**Location:** `internal/landingshed/finalize_hold.go:130`

**Issue:** A resumed run can have a queue entry with no outcome.
The wait gives it the failed outcome through `keepOutOfBatches`, and nothing takes it back.
`Store.Join` keeps a failed outcome, and `decideQueueAction` then answers `queueAlone`.
The run still lands correctly, but alone.

### [LOW] A failed hold read of a batch member is not logged

**Location:** `internal/landingshed/finalize_batch.go:71`

**Issue:** `m.deps.Hold.read().stands()` drops the error.
The run is rightly left out, but nothing says why.

### [LOW] A replay names the wrong field

**Location:** `internal/boardengine/replay.go:749`

**Issue:** `refusedDependency` now covers `holds`, while its two messages, here and at line 863, still say "depends on".
The reader is sent to `depends_on` for a slug that stands in `holds`.

### [LOW] The pause help leaves out the held landing

**Location:** `internal/loomcli/cli.go:479`

**Issue:** The help names only the parent lock wait as one that `--after` ends mid-row, and says that the resumed row "waits for the lock again".
The same flag now ends the wait for a held landing.

## Rejected

- Held time counts toward the row-overrun bound once the hold ends (lens:code-correctness): D7 asks for the treatment a parent lock wait gets, and that wait's time counts at the row too. The stall also goes away as soon as the run's next gate is at work.
- A failed last status write leaves the board showing the hold (lens:code-correctness): the write is logged, and the next change of the run's status replaces the text. The claimed effect on run places is wrong, since `landingHeld` also needs an action that still holds the task.
- `lym board list --text` shows no holds (lens:code-affected-set): D9 names the README, the hub view and the board page, which all mark held tasks, and the lens itself says the record does not ask for this output.
- The comment on `RunStatusShowing` names only the implementer row (lens:code-affected-set): the sentence is still true, and it does not claim to be the only use.
- `DeclaredWait` reads the wait record and not the board's reading of the holds (lens:code-scope): the behaviour D7 asks for is built, and the record also covers the wait on an unreadable board.
