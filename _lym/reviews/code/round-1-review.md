---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/battencli/catchup.go#catchUpRun
    summary: A run detached while the dobby runs is met by its own pass's scoped catch-up, which now succeeds and ignores report.Detached, so no notice goes out until an unrelated event owes the dobby's catch-up
    fix: "Choose one. (a) Accept that only the dobby's owed catch-up reports a detached run, and say so in the doc comment of `reportDetached` and in `internal/dobbyengine/doc.go`'s catch-up bullet. (b) Make the pass report it: in `catchUpRun`, when `slices.Contains(report.Detached, c.slug)`, return nil as now but hand the detach to the dobby, for example through a new pass exit the dobby's `passExited` reads to call `oweCatchUp`, so `reportDetached` posts its one notice on the next tick; the pass must still go on, never be refused. Unverified: whether battencli has a notice channel of its own that a pass may post through instead."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/catchup.go#CatchUp
    summary: A run owned elsewhere whose pair here is detached by hand still goes to HandOver, whose pair push fails on the detached HEAD, so the catch-up fails and holds the whole hub
    fix: "In `CatchUp`'s switch, add a case before `case run.OwnedElsewhere:` for `run.OwnedElsewhere && run.Detached` that appends the slug to `report.Detached` only, never to `OwnedHere` (whose pause intents are for runs owned here), and calls no `HandOver`. `readRunForCatchUp` already sets `Detached` for any standing pair, owner aside. Extend the `CatchUpRun.Detached` and `CatchUpReport.Detached` doc comments and `doc.go`'s catch-up bullet to say the hand-over also waits. Add a row to `TestCatchUp` with `{Owner: \"m2\", OwnedElsewhere: true, Ahead: true, Detached: true}` asserting no hand-over call and the slug listed in Detached."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/catchup.go#readRunForCatchUp
    summary: ReadDetachState runs a full git status of every pair's code worktree on every catch-up for Dirty paths the catch-up discards, and a failure of that read now fails the catch-up for every run
    fix: "Read only the head and the marker: add to `internal/fabricengine/detach.go` an exported `ReadHeadDetached(l *lymcwd.Location) (detached, marker bool, err error)` built on `newSnapshotReader(l.HubPath, nil).headRef(l.WorktreePath())` and `ReadDetachMarker(l)`, and call it from `readRunForCatchUp` in place of `ReadDetachState`."
---

### [MEDIUM] A detach met by the run's own pass is never reported

**Location:** `internal/battencli/catchup.go#catchUpRun`

**Issue:** The entry asks the catch-up to report a detached run once.
`reportDetached` runs only after the dobby's own catch-up, which is owed only at a start, after a sleep, a hand-over or a pass exiting origin-wait or catch-up-refused.
A run detached mid-run meets its own pass's catch-up first (`internal/battencli/wire.go:951`); before this change that catch-up failed and the pass exit owed the dobby's catch-up (`internal/dobbyengine/passes.go:618`).
Now the scoped catch-up succeeds, `catchUpRun` reads only `HandedOver`, and nothing owes the dobby's catch-up, so the common case of the incident gets no notice.
Which channel the report takes is the author's call, hence `decision`.

### [LOW] An owned-elsewhere run detached here still fails the catch-up

**Location:** `internal/dobbyengine/catchup.go#CatchUp`

**Issue:** The `OwnedElsewhere` case precedes the new detached case.
`HandOverOwnedElsewhere` pushes the pair through `pushOwedRunCommits` (`internal/pairteardown/handover.go:313-317`, `355-360`), which fails on a hand-made detached HEAD, and the failure is joined into the catch-up's error, keeping it owed for the whole hub: the defect the entry names, in a rarer shape.

### [LOW] The detach read scans dirty paths it never uses

**Location:** `internal/battencli/catchup.go#readRunForCatchUp`

**Issue:** `ReadDetachState` also runs `allDirtyPaths` (`internal/fabricengine/detach.go:146`), a `git status` of the whole code worktree, once per pair per catch-up.
Only `Detached` and `Marker` are read, and an error from the status read now aborts the catch-up before any run is acted on (`internal/dobbyengine/catchup.go:101-104`).

## Rejected

- code-correctness finding 2 (a detached run skips the prime's records push): the entry asks the catch-up to skip the run as one with nothing to push, and `readRunForCatchUp` checks the prime's records side for every run, so whenever the prime's records are ahead every other run in scope reads Ahead and `pushOwedForCatchUp` pushes the prime first; the summary's claim holds.
- code-tests finding (no test pins the detach-marker case): a break there delays a push to the next transition's pusher and loses no data nor corrupts a record, so under the rubric's test-economy rule a missing test for that single branch is no finding.
