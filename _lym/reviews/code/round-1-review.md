---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/battencli/predrive_test.go:46
    summary: "The changed test scripts the board's claim by hand in the ClaimStart seam, a new stand-in for boardengine that PATTERN-test-stand-ins forbids"
    fix: "In TestFreshStartCommitsWorktreeCreateThroughTheSeam, replace the closure that returns !drafted with one that records its arguments and passes the call to a real board. Build that board in the subtest with boardengine.New(boardengine.Config{Path: t.TempDir(), Readme: \"Home.md\", DesignPrefix: \"proposal-\", Types: []boardengine.Label{{Name: \"bug\"}}, SkipGit: true}), as internal/boardengine/runlock_test.go does at tier0. File the task with UpsertTask(slug c.slug, title, kind task, labels [bug]), which leaves it a draft, and set c.owner.ClaimStart to call board.ClaimRunStart. After the refused hook, check that the entry still reads draft, then release it with board.SetStatus(c.slug, nil) in place of drafted = false. After the second hook, check that the entry reads \"starting · Worktree-Create\". Keep the existing assertions on the refusal text, the absent status, the commits and the recorded claims. Unverified: that the test still fails once the claim is taken out of seedAbsentStatus; check it by removing the call once."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/runlock.go:166
    summary: "RunDraftError names lym tender pause --hold first, and that verb refuses a run whose pair does not exist yet, which is the window the task is about"
    fix: "In RunDraftError.Error, say when each way works: the pause holds the run once its pair exists, and a run still at Worktree-Create has no pair, so only the cancel stops it. For example: to hold the run, pause it with `lym tender pause <slug> --hold \"<reason>\"`, which needs the run's pair, so a run still at Worktree-Create takes it only once the pair is made; to end the run at any row, run `lym batten cancel <slug>` from the hub's prime worktree, which leaves the entry a draft. Update the Error doc comment to match. The strings the draftRefusal rows of runlock_test.go look for stay in the text. Do not change the pause verb, which lies outside this task."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/runlock.go:179
    summary: "A draft still answers ok while the run goes on when the run status was first cleared with null or replaced by another word, since checkRunDrafts reads only the loaded board status"
    fix: "Let the check also see a run the board status no longer shows. Add a seam to boardengine.Config and Board beside PairExists, such as RunUnfinished func(slug string) bool, nil reading every run as absent. In boardCriticalSectionRollingBack pass it to checkRunDrafts, and refuse an entry that was no draft in loaded and is a draft in after when its loaded status is a run status or the seam reports a run. Set the seam in setLayoutSeams of internal/hubboard/layoutseams.go, whose Config both lym board and lym view load; there it reads batten's status file of the slug, shedrun.StatusFile over the hub's prime location, and reports true for a status that is neither done nor cancelled. hubboard already depends on internal/state and internal/shedengine. RunDraftError must then word an entry with no run status, since Status may be empty. Keep null itself passing, as the row \"set-status to nil\" pins and the panel's release refusal names it. Add one row to TestRunLock with the seam set: a null, then a draft by a user, refused. Unverified: how setLayoutSeams gets the prime's location when layout is a task or beam worktree, and what an unreadable status file should answer; I did not read a resolver for either."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/seedstatus.go:28
    summary: "The claim lands before the status file is written, so a failed status write leaves the entry at starting with no run, which the dobby neither lists nor starts again, and the error names no way forward"
    fix: "In seedFreshStatus, split the first return. When state.UpdateJSON returns an error while seeded is true, the closure succeeded, so the claim was made and the write after it failed. Return that error wrapped with %w and the way forward: the board entry stays claimed with no status, so fix the cause, then run \"lym batten run <slug>\" again, which takes the same claim, or end it with \"lym batten cancel <slug>\". The re-run works because the start guard refuses only a draft and ClaimRunStart answers claimed for an entry that already carries the status. The dobby posts the text to the orch as a refused start. Correct the comment above the claimFreshStart call, which now reads as if no such state were left. Add no test: the case is neither critical nor one that failed before."
  - id: F5
    severity: LOW
    class: decision
    origin: handler
    location: internal/boardengine/ownerplan.go:85
    summary: "The Worktree-Create row's second claim pulls the board and writes the run status over a draft that another machine pushed first, so that machine's set-status answered ok while the run goes on"
    fix: "Defer to the run's parent, with two choices. Accept the gap: it needs set-status on a machine other than the run's owner within the seconds of a start, and the change description already names it. Or build it: planOwnerWrite leaves a draft task unwritten under a Claim and reports it in a new field of OwnerWrite, claimBoardEntry refuses the row on that report with the release as way forward, and the status seam's halted transition at Worktree-Create, which goes through SetRunStatus and admits every entry, must then leave that draft standing too. Without the last part the halt itself writes over the draft."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedverbs/step.go:31
    summary: "The KindBusy comment lists its causes as held elsewhere or no longer seeded, and a start refused over a draft entry now reports that kind too"
    fix: "End the KindBusy comment's last clause with: refusing because the run is held elsewhere, no longer seeded or not released."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/doc.go:360
    summary: "The new RunDraftError lines sit between the scope refusal and its sentence \"The refusal is a *RunLockedError\", which now reads as if it spoke of the draft refusal"
    fix: "In the Run lock section of doc.go, change that later sentence to open with \"The refusal of a scope change is a *RunLockedError\", and leave the rest of the line as it is."
---

# Code review, round 1

The change does what the board entry asks on its main path.
A fresh start claims the entry under the board's write lock and gives way to a draft task, and a draft over a run status is refused through `set-status`, an upsert, a batch and a merge.
The blocking finding is about the test, not the behaviour.
`lym gate test ./internal/boardengine ./internal/battencli` ran tier0 on the farm: 2468 passed, 0 failed, 22 skipped.
Neither the race against a live dobby nor the integration tiers were run in this review.

## What the focus entries came to

- **Writers of a draft status.**
  Cancel, teardown and the refused Sketch write through `SetStatus` or `SetRunStatus` and pass.
  The board verbs and the browser panel go through the judged path.
  Each writer lands on the right side; the gap is the status the check reads (F3).
- **Paths that start or resume a run.**
  Both pre-run hooks claim through `seedFreshStatus`.
  A resume finds a run status on the entry, so a draft was refused before it, bar the case in F3.
  The second claim can still write over another machine's draft (F5).
- **The local claim before the owner claim.**
  The owner check runs first, on a board it has just pulled, so an entry owned elsewhere is not claimed.
  A later failed owner write leaves the claim standing, as it did before this change, and the same verb resumes the run.
  A failed status write is F4.
- **The pause and the cancel as ways forward.**
  The cancel accepts an entry with a run status and nothing else left.
  The pause needs a pair (F2).
  An action never carries a run status, and a beam project takes both once its pair stands.
- **The refusals on the start path.**
  The gave-way refusal works from the state it leaves: a seed, no status and no pair.
  The dobby posts it once and starts the task again after a release, since the changed entry resets the backoff.
  The driver leaves a `busy` step alone, which fits.
- **Comments and docs.**
  Their claims match the code, apart from F6, F7 and the "from then on" wording that F3 makes true.

### [BLOCKING] The start test scripts the board by hand

**Location:** `internal/battencli/predrive_test.go:46`

**Issue:** The test fills `ClaimStart` with a closure that answers `!drafted`.
In production `hubOwnerSeams` fills that seam from `boardengine`'s `ClaimRunStart`, so the closure simulates another module of the repository.
`PATTERN-test-stand-ins` says "No change adds a stand-in this rule forbids", and the review's constraints make each violation blocking.
It also matters here: the refused draft and the later claim are the behaviour the task is about, and no test joins the hook to the real board.
A real board without git already runs at tier0 in `boardengine`'s own tests.

### [MEDIUM] The refusal names a pause that is refused while the run is being started

**Location:** `internal/boardengine/runlock.go:166`

**Issue:** The claim gives the entry a run status before Worktree-Create makes the pair.
From then until the pair exists, `lym tender pause <slug> --hold` answers that the slug "has no pair in this hub" (`internal/tendercli/cli.go:285-295`).
A run halted at Worktree-Create stays in that state.
The entry asks for a refusal that names the way forward for a run that "is being started", and only the cancel works there.
All three forks found this.

### [MEDIUM] A cleared run status lets the draft through

**Location:** `internal/boardengine/runlock.go:179`

**Issue:** `checkRunDrafts` collects only entries whose loaded status is a run status.
A `set-status` with null, or with a word such as `active`, passes on a running task.
A `set-status` to `draft` after it answers ok, and the run's next transition writes over the draft through `SetRunStatus`.
The entry says that in no case does the call answer ok while the run goes on.
A caller who has just been refused may well try this, since null is the documented release.

### [LOW] A failed status write strands the claimed entry

**Location:** `internal/battencli/seedstatus.go:28`

**Issue:** `state.UpdateJSON` runs the closure, which claims the entry, and then writes the file.
When that write fails, the entry reads `starting · Worktree-Create` with no status file.
The dobby starts only entries with an empty status, and `battenRunsWhere` lists only runs with a status file, so it neither retries nor shows the run.
Before the change the entry kept its empty status and the dobby tried again.
A process that dies between the two writes leaves the same state, for a window of one file write.
Two forks rated this MEDIUM; it is LOW here because the case is rare and one command recovers it.

### [LOW] The second claim writes over another machine's draft

**Location:** `internal/boardengine/ownerplan.go:85`

**Issue:** `claimBoardEntry` pulls the board and then sets the claim on the entry whatever its status is.
A draft that another machine pushed before this machine's first claim reached origin wins the replay, and the second claim then replaces it.
No worktree exists yet at that point, so the start could still give way.
The change description names cross-machine drafts as left alone, and the entry makes no such exception.

### [NIT] KindBusy does not name the new cause

**Location:** `internal/shedverbs/step.go:31`

**Issue:** The comment closes its list with "held elsewhere or no longer seeded".
`internal/battencli/arm.go:812` now maps a draft entry to the same kind.

### [NIT] The run lock doc blurs two refusals

**Location:** `internal/boardengine/doc.go:360`

**Issue:** The section now introduces `*RunDraftError` and a few lines later says "The refusal is a *RunLockedError".
That sentence speaks of the scope refusal described above both.

## Rejected

- The claim takes a draft beam project (lens code-scope, LOW): the start guard already skips the draft check for a beam project, since a cancel leaves it a draft and `lym beam create` starts it from there; giving way would break that restart, and the entry's incident concerns tasks.
