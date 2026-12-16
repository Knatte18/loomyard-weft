---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/fabriccore/cleanup.go:149
    summary: "With the default empty branch prefix, an origin-only branch made under another machine's prefix gets a slug no ledger entry has, so the branch of that machine's standing run is listed and --apply deletes it."
    fix: "In OriginOnlyBranches, cut the slug after its last \"/\" once SlugOfBranch has returned it: `slug := SlugOfBranch(facts.BranchPrefix, warpBranch)` then `slug = slug[strings.LastIndex(slug, \"/\")+1:]`, importing strings. Leave SlugOfBranch itself alone, since the local sweep and the task-branch sweep call it too. A prefix that holds no \"/\" still hides the slug, so in readOriginOnly (internal/fabricengine/cleanuporiginonly.go) also set RunStands when the branch name without its records suffix ends in the slug of any run in `running`; that is the suffix rule pattern/PATTERN-pair-remote.md already states for archive tags. In internal/fabriccore/cleanup_test.go, extend ListsTheBranchesOnlyOriginHoldsThatNoRunNeeds with a call under BranchPrefix \"\" that expects slug \"left\" for \"team/left-weft\"."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/cleanuporiginonly.go:77
    summary: "An origin board tip that lacks the ledger file reads as a board with no runs and no owners, so every origin-only branch is offered for deletion instead of being kept."
    fix: "In originRunLedger, after the blobAt call and its error check, return an error when `len(data) == 0`, such as `fmt.Errorf(\"origin's board tip %s holds no %s to read the runs from\", tip, ledger.File())`. blobAt returns nil data and a nil error for an absent path, so leave blobAt alone, since its other callers rely on that. readOriginOnly then returns the error and Cleanup reports it in origin_only_skipped_reason."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/cleanuporiginonly.go:53
    summary: "A branch whose board entry has a run status that this machine owns is silently left out, although the goal lists every origin-only branch but a live pair's and another machine's run's; the envelope gives no entry and no reason."
    fix: "Keep the guard against deletion but name the branch. Add a field to fabriccore.CleanupBranchFacts, such as RunHere, and in readOriginOnly set RunStands only for `elsewhere` and RunHere for a run status when the owner is not elsewhere. In CleanupEntries add a case before `case !facts.Apply` that, for RunHere, sets entry.Skipped and entry.SkippedReason to a text saying the branch is kept because a run still stands at its board entry. In cleanupRun.candidates (internal/fabricengine/cleanup.go:129) also pass over an entry that is Skipped, or --apply would sweep it. Widen the comments on Skipped and SkippedReason in internal/fabriclayout/verbresults.go, which name only a held teardown lock. Update the texts that say the branch is not listed: the cleanup help in internal/fabriccli/fabric.go (its Long is capped at 2000 bytes by cmd/lym/clitree_test.go), internal/fabriccli/doc.go, the added bullet in pattern/PATTERN-fabric-boundary.md, the Cleanup and CleanupEntries comments and _lym/landing/summary.md. In CleanupRemoteSweepsAWeftBranchOnlyOriginHolds, expect a skipped entry for \"adopted\" and still none for \"elsewhere\"."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/fabriccore/cleanup.go:145
    summary: "After a review pair's records branch is swept locally, the next cleanup --apply --remote takes the reviewed author's branch of the same name on origin, unless the board shows a run for it; PATTERN-pair-remote says no verb deletes a branch on origin for a review pair."
    fix: "Leave the code in place and defer to the run's parent, who picks one of two. (a) Keep such a branch: leave out of the origin-only listing a branch whose slug has a local set-aside tag (setAsideTagPrefix in internal/fabricengine), which also keeps the leftover of a finished review. (b) Accept the delete, since the goal names a leftover of a pair removed after its review was done and the tip is archived first, and state in the review-pair section of pattern/PATTERN-pair-remote.md that a later origin-only sweep may take the author's branch when the board shows no run for it. The same choice covers a pair made by hand on another machine, which has no board entry and so cannot be seen from here."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/fabriccore/cleanup.go:234
    summary: "For a branch handed to the detached child, the entry reports an archive_tag before any tag exists; when the child finds the branch moved or fails to tag, the envelope has named a tag that was never made."
    fix: "In describeOrphan's RemoteHandedOff case set only entry.RemotePending and leave entry.ArchiveTag empty. In internal/fabriclayout/verbresults.go, extend the ArchiveTag comment to say it is empty while RemotePending is set. Drop ArchiveTag from the wantEntry of ABranchOnlyOriginHoldsIsHandedOverWithNoLocalStep in internal/fabriccore/cleanup_test.go; that the row still fails once the case is broken rests on its RemotePending field, which is unverified by a run."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:16
    summary: "The change description says a moved branch's remote_kept_reason says so, but outside a test binary the child runs detached, so the command's entry carries only remote_pending and the kept reason reaches the log alone."
    fix: "Replace the sentence on line 16 with: \"A branch that moved since the listing gets neither the tag nor the delete. The child finds that after the command has ended, so the reason is in the log and not in the entry.\" Keep line 17 on remote_pending."
  - id: F7
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/fabriccli/cleanupremove_integration_test.go:303
    summary: "No test drives the fail-closed read of origin's board, so a change that turns an unreadable ledger into an empty one, which deletes records branches, would pass."
    fix: "Extend CleanupRemoteSweepsAWeftBranchOnlyOriginHolds rather than adding a test. Push the origin-only branches first, and before the board file is committed to origin run `cleanup --apply --remote` once; assert exit 0, a non-empty origin_only_skipped_reason, no entry for the branches and each branch still on origin. Then commit the board and go on as now. This needs F2's fix. Unverified: that the hubforge fixture's origin board branch holds no board file at that point; when it does, remove the file on origin with a commit first."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/cleanup.go:196
    summary: "The re-read under the teardown lock looks at this machine only, so a run another machine claims after the listing, without moving the branch yet, does not stop the delete."
    fix: "Move the ledger and owner read of readOriginOnly into a helper that answers for one slug whether a run needs the branch, and call it in readUnderLock's `branch.OriginTip != \"\"` block with freshly listed origin tips. Set orphan.Live when a run now needs the branch, so it gets no step and no entry. Set orphan.ArchiveError, worded as a failed re-read of origin's runs, when the read fails. A short window up to the child's delete remains, and the archive tag covers it."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/cleanuporiginonly.go:47
    summary: "Owners come from origin's ledger but the parent chain from the local board, so an entry the local board lacks reads the prime's owner instead of its beam's and can be listed although another machine owns it."
    fix: "Keep hubgeom.ParentOf as the one parent resolver, as PATTERN-owner-machine requires. In readOriginOnly, also read the local ledger file, fabriclayout.BoltDir(l.HubPath) joined with ledger.File(), through ledger.Runs, and set RunStands for a slug that origin's ledger holds and the local one lacks, since its parent cannot be told here. Treat a failed local read as an error, and an absent file as a ledger with no entry. Let a run status owned here, as F3 lists it, yield to this rule. The \"adopted\" entry of CleanupRemoteSweepsAWeftBranchOnlyOriginHolds is on origin's board alone, so to see F3's entry the test must commit it to the local board too."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/fabric.go:409
    summary: "The --remote flag help still says it only deletes each deleted branch's copy and requires --apply, while the flag now also takes branches only the remote holds and lists them without --apply."
    fix: "Reword the flag's usage string to: \"also sweep the remotes: list leftover branches there, and with --apply irreversibly delete them and each deleted branch's copy, visible to every other clone\"."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriclayout/verbresults.go:78
    summary: "The RemoteKeptReason comment names only a move after the archive read the tip, while an origin-only branch is kept for a move since the listing, with no archive made."
    fix: "Add one line to the comment: \"For an OriginOnly branch it moved since the sweep listed it, and no archive was made.\""
---

The merged pull request half does what the goal asks.
The origin-only half can delete a branch it must keep, so the verdict is BLOCKING on F1.
This review read code and records and ran no tests.

### [BLOCKING] An empty prefix hides another machine's run

**Location:** `internal/fabriccore/cleanup.go:149`

**Issue:** `SlugOfBranch` first asks whether the branch has the configured prefix, and every string has the empty one.
With no prefix set, `team/left` therefore comes back whole instead of as `left`.
`fabric.branch_prefix` is a per-machine key and is empty by default, so two machines of one hub can differ.
The ledger holds the run as `left`, so `running["team/left"]` is false.
`Owners.Effective` returns an empty owner for an entry it does not hold, so the branch does not read as owned elsewhere either.
It is then listed, and `--apply` deletes it while its tip stands still.
The goal rules this out: "no run another machine owns".
The tip is archived first, though under the wrong slug, `archive/team/left/`.
The core test runs only under the prefix `team/`, which takes the other path.

### [MEDIUM] A board tip without the ledger file reads as no runs

**Location:** `internal/fabricengine/cleanuporiginonly.go:77`

**Issue:** `blobAt` answers an absent path with nil data and no error.
`Runs` and `ParseOwners` both read empty data as a board with no entry.
Every origin-only branch then passes both checks, and `origin_only_skipped_reason` stays empty.
The added `PATTERN-fabric-boundary` text says the opposite: "A ledger or an owner it cannot read keeps every such branch."

### [MEDIUM] A run that stands here hides its branch without a word

**Location:** `internal/fabricengine/cleanuporiginonly.go:53`

**Issue:** The goal lists a branch with no local branch, no live pair and no run another machine owns.
The diff also leaves out any branch whose entry has a run status, a halted run of this machine included.
Not deleting it is sound, since the branch may be the run's only copy of its records.
Not naming it repeats the reported fault for these branches: the operator must read origin by hand.
The shed driver guide sends a driver to this command for a stranded records branch, and there it would report success and do nothing.

### [MEDIUM] A later sweep can take a reviewed author's branch

**Location:** `internal/fabriccore/cleanup.go:145`

**Issue:** A review pair's records branch has the author's branch name.
The first sweep sets the local one aside and leaves origin alone.
The next sweep finds that name on origin with no local branch, and nothing marks it as the author's.
A run status or another owner on the board keeps it; an entry without either, or no entry, does not.
`PATTERN-pair-remote` says "no verb archives or deletes a branch on origin for it".
The goal also names a leftover "of a pair removed after its review was done", so the two pull apart and the choice is the parent's.

### [MEDIUM] The entry names an archive tag that may never exist

**Location:** `internal/fabriccore/cleanup.go:234`

**Issue:** In production the job goes to a detached child, and the entry is written as soon as the child has it.
`archive_tag` is filled then, before the child has read origin.
A moved branch gets no tag, and a failed tag push stops the job, so the field can name a tag that origin does not hold.

### [MEDIUM] The change description promises a reason the command cannot give

**Location:** `_lym/landing/summary.md:16`

**Issue:** `holdTeardown` runs the job in process only in a test binary.
Elsewhere `childHold.finish` returns at once, so `describeOrphan` never sees the child's result.
`noticeRemoteTeardown` writes a kept branch to the log and mails nothing.

### [MEDIUM] The fail-closed board read has no test

**Location:** `internal/fabriccli/cleanupremove_integration_test.go:303`

**Issue:** The scenario seeds a readable board on origin before its first origin-only sweep.
No step drives a missing board file or any other unreadable input, and no core row sets `OriginOnlyError`.
The guard is all that keeps every origin-only branch when the runs cannot be read.

### [LOW] A claim made after the listing is not seen

**Location:** `internal/fabricengine/cleanup.go:196`

**Issue:** The ledger and the owners are read once, before the first orphan is swept.
Under the lock the sweep reads this machine's worktrees and local branch again, and the child compares origin's tip.
A pair add on this machine is stopped by the teardown lock and those reads.
A claim on another machine that has not moved the branch yet passes all of them.

### [LOW] The parent chain comes from the local board

**Location:** `internal/fabricengine/cleanuporiginonly.go:47`

**Issue:** `hubgeom.ParentOf` falls back to the local board when the pair has no origin record here.
An entry that board lacks resolves to the prime, so a member of a beam owned elsewhere reads the prime's owner.
An entry with a run status is kept anyway, so only one without it is exposed.

### [LOW] The flag help describes the old behaviour

**Location:** `internal/fabriccli/fabric.go:409`

**Issue:** The long help of the same command says the flag lists branches only the remote holds and that `--apply` deletes them.
The flag's own line names neither.

### [NIT] The kept-reason comment misses the new case

**Location:** `internal/fabriclayout/verbresults.go:78`

**Issue:** The diff updated the `ArchiveTag` comment for origin-only branches and left this one as it was.

## Focus verdicts

- **Hand-over to the child:** the teardown lock, the re-read of the local branch and the compared tip stop a local pair add and a moved branch. A claim on another machine is the gap, F8.
- **Which branches a run needs:** F1, F2, F3 and F9. A `done` or queued entry owned here does not keep its branch, as the goal asks.
- **Merged pull requests:** not a defect. The proof is tied to the tip, the delete is leased to that tip, an open pull request still wins, and a failed lookup or an older page keeps the branch. The dry run and apply use the same facts.
- **Envelope:** F5 and F6. The counts are right, and a records store with no origin is reported in `remote_skipped_reason`.
- **Tests:** F7. The squash-merged step does reach the real gate, and `never-merged` shows the gate would refuse without the proof.
- **Text against code:** F3, F10 and F11.

## Rejected

- The shed driver guide should name `lym fabric remove <slug> --remote` for a halted run's branch (lens code-affected-set): merged into F3, since a named kept entry gives the driver the reason.
- `fabriccli/cleanup.go` importing `pairteardown` extends a layering debt: `fabriccli` already wires the same seams from that package in `remove.go`, and the moved body adds no new import to the package.
- The substituted pull request lookup is a forbidden stand-in: it replaces the package's own function seam, as the open pull request lookup beside it already did.
- The single-page listing of closed pull requests can miss a merged one: it then keeps the branch, which its comment says.
- One unreadable owner keeps every origin-only branch: this is the declared fail-closed choice, and the reason names the slug.
