---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-affected-set
    location: docs/research/bug-hunt-fabric.md:3
    summary: "The diff fixes seven of the study's twelve filed faults but leaves its preamble and index entry saying nothing has acted on it, against PATTERN-research-preamble."
    fix: "In docs/research/bug-hunt-fabric.md, keep `status: open` (five filed faults stay unfixed: board-note-slug-path-escape, board-write-error-after-save, board-replay-skips-write-checks, boardserve-refuses-landed-write, boardserve-exit-skips-drain) and replace the `outcome` value with: open; seven of the twelve filed faults are fixed (anchor-resume-drops-edits, droplocal-resets-unread-tip, archive-tag-noop-recorded, pull-replays-ended-runs, prune-failed-probe-reads-clean, remove-any-error-reads-no-origin, ledger-prune-drops-handovers), and the five board and board-server faults stay open. In docs/research/README.md, replace the bug-hunt-fabric entry's line `Outcome: open; nothing has yet acted on the study.` with an Outcome line carrying the same text, opening with `open`. Leave the rest of the report unchanged. cmd/lym/researchpreamble_test.go checks that the two agree."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabriccore/anchor.go#UnaccountedMoveChanges
    summary: "The resume refuses the move's own unstaged states, such as a worktree-side deletion under the old anchor with its untracked copy under the new one, which a kill inside git mv or a half-failed undo leaves, and words them as changes the move did not make."
    fix: "Add a field to fabriccore.MoveChange, e.g. `SameAsSource bool`, that reports whether an untracked file under `to` has the same content as HEAD's blob at the path it moved from (the inverse of MoveUnderAnchor). In UnaccountedMoveChanges, count as the move's own a pair made of a worktree-side deletion (Index ' ', Worktree 'D') of p under `from` and an untracked entry ('?','?') at MoveUnderAnchor(p, from, to, names, markerName) with SameAsSource set. Count each half only when its partner is in the list. In refuseUnaccountedMoveChanges (internal/fabricengine/anchortarget.go), fill SameAsSource for each untracked entry under `to`: read the file through os.OpenRoot(weftPath) and compare it with HEAD's blob at the source path. Unverified: which gitrepo read returns a blob's bytes. gitrepo has ResolveSHA (merge.go:306) and WriteBlob, but no hash-object reader was found. Add rows to TestAnchorRules/UnaccountedMoveChanges: a paired ' D' plus '??' with SameAsSource is own; the same pair without it is not; a lone ' D' is not."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/broadsync_test.go:348
    summary: "ReplayStopsWhileOriginsBoardTipIsUnreadable hides the Bolt .git, so PushPairAnchored fails earlier in fetchBoltBranch and never reaches weftEndedCandidates; the row passes on the old code too."
    fix: "In the row, stop hiding the Bolt checkout's .git. Make the board's upstream tip unreadable past the fetch instead: point the board branch's upstream at a branch origin lacks, e.g. `mustGit(board, \"config\", \"branch.\"+<board branch>+\".merge\", \"refs/heads/absent\")`. fetchBoltBranch's Fetch then succeeds, and UpstreamSHA wraps ErrRefNotFound (gitrepo/blobread.go:456). Then assert the returned error's text contains `read origin's board tip`, alongside the two tip assertions the row already makes. Unverified: that git fetch succeeds with that merge setting, how the test reads the board's branch name, and that the row fails once weftEndedCandidates is reverted to log and return none."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/fabriccli/anchor_integration_test.go#TestCommand_Anchor
    summary: "No test drives the resume of a killed anchor move: neither one with a file written under a wired name after the kill, which must be refused and kept, nor a plain killed move, which must still finish. The new code guards data loss and only its pure core rule is tested."
    fix: "Add a subtest to TestCommand_Anchor that simulates a killed move of a pair from `.` to `sub`. Run `git mv _lym sub/_lym` in its weft, then write a move record at fabriclayout.MoveRecordPath(weft) with A `.`, B `sub`, Kind move and a PID that is not alive. Then write `_lym/after-kill.md` in the weft and run `lym fabric anchor <pair> --set sub`. Assert the refusal names `_lym/after-kill.md` and the file still stands. Then delete the file, run the verb again, and assert the weft's marker reads `sub` and the record is gone. Unverified: how a fabriccli test writes the record file (writeMoveRecordFile is unexported in fabricengine), and that a dead PID reads as interrupted through recordNamesLiveHolder (fabricengine/moverecord.go:74)."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabriccore/anchor.go#UnaccountedMoveChanges
    summary: "The rule takes as the move's own any staged addition under the new anchor and any staged deletion under the old one, each with no partner, and a staged rename whose content a writer changed after the kill. The restore then unstages and cleans such a change with no refusal."
    fix: "In UnaccountedMoveChanges, count a staged 'A' at path q under `to` as own only when the list also holds a staged 'D' at a path p under `from` with MoveUnderAnchor(p, from, to, names, markerName) == q, and count that 'D' only with its partner. For an 'R' entry and for such an 'A', also require a content-identity field (the one F2 adds, or a twin of it for the index blob) that the engine fills by comparing the index blob at Path with HEAD's blob at the source. Add rows: a lone 'A' under `to` is not own; a lone 'D' under `from` is not own; an 'R' whose content differs is not own. Unverified: which gitrepo read gives the index blob of a path."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/destroy.go:2467
    summary: "The tip re-check runs after removePath has already deleted the records checkout's untracked files, so a refusal leaves the branch unmoved with those files gone."
    fix: "In DropLocal's act loop, also call requireTipStands(plan.repo, plan.req.target, plan.tip) right after keepArchiveTag and before the `for _, rel := range plan.untracked` removal loop, wrapping its error the same way. Keep the existing call before ResetKeep. Extend TestDropLocal_KeepsACommitMadeAfterItTaggedTheTip only if its pair has a records plan with untracked files; otherwise leave the test as it is."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/destroy.go:2483
    summary: "A commit made between requireTipStands' HEAD read and ResetKeep is still moved off the branch with no tag, since git reset --keep takes no expected old value."
    fix: "Right after plan.repo.ResetKeep(plan.onto) succeeds in DropLocal, read the previous tip with plan.repo.ResolveSHA(\"ORIG_HEAD\"), which git reset sets. When it differs from plan.tip, keep it under keepArchiveTag(own, reader, plan.repo, slug, previous) and return an error naming that tag and the new commit, so no commit leaves the branch untagged. Unverified: that ResolveSHA accepts ORIG_HEAD in a linked worktree, where ORIG_HEAD is per-worktree."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/fabriccli/removeorigin_test.go:63
    summary: "TestReconcileForRemove_FailsOnAnOriginRemoteItCannotRead builds a hub with no records repository, not the unparseable remote config its name and the remove.go doc describe."
    fix: "Rename the test to TestReconcileForRemove_FailsWhenTheRecordsRepositoryIsMissing and reword its doc comment to say the read of the missing records repository's remote is no missing remote, so the removal stops. Keep the body as it is."
---

### [BLOCKING] The bug-hunt study's preamble and index entry still say nothing acted on it

**Location:** `docs/research/bug-hunt-fabric.md:3`

**Issue:** The study's filed-faults table (`bug-hunt-fabric.md:35-48`) lists all seven faults this diff fixes, by slug.
Its preamble still reads `status: open` and `outcome: open; nothing has yet acted on the study.`, and so does the index entry at `docs/research/README.md:61`.
`PATTERN-research-preamble` says a change that acts on a study updates the report's preamble and its index entry in the same change.
The range changes no file under `docs/`.

### [MEDIUM] The resume refuses the move's own unstaged leftovers

**Location:** `internal/fabriccore/anchor.go#UnaccountedMoveChanges`

**Issue:** The rule accepts only the marker and staged `D`, `A` or `R` entries.
`moveWeftContent` renames through `repo.MovePath` (`anchormove.go:105`), and git mv moves the worktree files before it writes the index.
A kill there, including a Ctrl-C to the verb's process group, leaves ` D` entries under the old anchor and `??` copies under the new one.
A failed undo leaves the same state: `restoreMovePathsToHead` resets the index (`destroy.go:2715`), then fails at `checkout --`.
`undoError` then tells the operator to re-run (`anchorchange.go:582`).
In both cases the re-run now refuses.
The refusal calls those entries "changes the interrupted anchor change did not make", and its way forward has the operator undo them by hand.
The code-correctness lens reproduced the status letters in a throwaway repository.
Before this change the resume recovered these states.

### [MEDIUM] The board-tip test row passes for another reason

**Location:** `internal/fabricengine/broadsync_test.go:348`

**Issue:** On the push path, `fetchBoltBranch` (`pushclassified.go:910`) runs before the replay reaches `weftEndedByOrigin` (`pushclassified.go:984`).
With the Bolt `.git` renamed, `UpstreamSHA` fails with an error other than `ErrNoUpstream`.
`fetchBoltBranch` then runs `board.Fetch()` in a directory that is not a repository, and that fails.
The row asserts only that some error came back, so it passes before and after the fix.
The pull caller (`pull.go:309` → `fabriccore/pull.go:305`) does stop on `EndedErr`, so the code is right.
Only the test does not pin it.

### [MEDIUM] No test drives a killed anchor move through its resume

**Location:** `internal/fabriccli/anchor_integration_test.go#TestCommand_Anchor`

**Issue:** Only the pure `TestAnchorRules/UnaccountedMoveChanges` rows cover the new code.
No test in `fabricengine` or `fabriccli` calls `BeginAnchorChange` over a standing record.
`fabriccli/anchor_test.go` fakes the engine seam.
A regression that put the restore back before the refusal, or that passed the wrong pathspecs or anchors to the status read, would pass every test.
That change would bring the data loss back.
A plain killed move that must still finish is also unpinned, so F2's class of break would go unseen.

### [LOW] Staged changes without a partner, or with changed content, count as the move's own

**Location:** `internal/fabriccore/anchor.go#UnaccountedMoveChanges`

**Issue:** `change.Index == 'A' && underAnchorNames(change.Path, to, names)` accepts any staged addition under the new anchor, including a file a session wrote and staged after the kill.
A lone staged deletion under the old anchor is accepted the same way.
An `R` entry with Worktree ` ` is accepted on its paths alone, so an edit made to the moved copy and then staged is accepted too.
`restoreMovePathsToHead` then unstages and `git clean`s each of them (`destroy.go:2715`, `2733`).
Each needs a staging step after the kill, so this is rarer than the unstaged edit the fix does catch.

### [LOW] DropLocal removes untracked files before it re-checks the tip

**Location:** `internal/fabricengine/destroy.go:2467`

**Issue:** `requireTipStands` sits after the `removePath` loop.
A refusal therefore returns with the untracked files already deleted and `path_removed` recorded, while the branch has not moved.
The re-run's plan no longer lists them.

### [LOW] A window between the HEAD re-read and the reset remains

**Location:** `internal/fabricengine/destroy.go:2483`

**Issue:** The takeover runs `ActionDropLocal` in its under-lock phase (`fabriccore/takeover.go:101-115`), which meets the record's "re-read HEAD under the lock" option as written.
A session committing in the pair's code worktree takes no lym lock, though.
A commit landing between `CurrentSHA` in `requireTipStands` and `git reset --keep` is still moved off untagged.
The window shrank from the per-target reads and tagging to one process start.
It is not closed.

### [LOW] The remove test's name describes a case it does not build

**Location:** `internal/fabriccli/removeorigin_test.go:63`

**Issue:** The test builds a prime with an origin remote and no records repository.
`RemoteURL` then fails to open the repository.
The name and the `remove.go` doc speak of a remote config git cannot parse.
The behaviour pinned is right, since only `ErrRemoteNotConfigured` takes the no-origin path, but the name misdescribes the case.

## Focus verdicts

- Anchor resume states: a killed move's ` D` and `??` leftovers are refused (F2). The marker always lives at the weft root as the bare `.lym-anchor` (`anchormove.go:116`), so the `markerName` compare is right. Git 2.53 paired renames of identical blobs to their matching paths, by both the handler's and the correctness lens's throwaway checks.
- The dropped post-restore `refuseUnsettledMoveSource`: the restore resets, checks out and cleans every pathspec under both anchors and the marker, so the check could never find anything. Nothing is lost. Adding `:(literal)` is safe: `movePathspecs` returns plain slash paths, and `restoreMovePathsToHead` already prefixes the same specs.
- Anchor tests: only the core table covers the new code (F4).
- DropLocal: the re-read sits in the takeover's under-lock phase. A window remains (F7). The test hook follows the existing `takeoverBeforePushHook` precedent. `untrackedOnPaths` moved so that `destroy.go` stays within its ratchet entry, and the commit says so.
- Records pull: both callers stop on the returned error (`pull.go:309` with `fabriccore/pull.go:305`; `pushclassified.go:984-987`). The test row does not reach it (F3).
- Prune: a protected `DirtyErr` candidate is skipped by `pruneGroups` (`fabriccore/prune.go:199-201`). Force lifts it, and an unowned candidate keeps its ownership text, as the doc comments say.
- fabric remove: a gone task worktree is settled before the reconcile (`remove.go:66-73`). A missing records repository is not a case the doc promises reads as unreachable (F8 covers the name).
- PruneLedger: every branch inside `Update` returns the right keep value. A `worktreeGone` error writes nothing. `ledgerEntryOwesWork` names the four fields the record lists.
- Commit messages and comments: each message matches its commit, and each `Root-Cause:` trailer names the defect it removes.

## Rejected

- `pairteardown.dropPairLedgerEntry` keeps only entries with landings (code-affected-set lens, finding 2). The record's goal names `PruneLedger` alone. Pair removal is a separate operator verb, and changing it would be unrequested scope. It is a candidate for its own board note.
- The scope lens found every change traced to a goal point, and none of its items needed a finding.
