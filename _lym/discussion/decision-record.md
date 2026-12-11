## Goal

```markdown
Seven fabric bugs, each found in review of the code, each with a one-line fix.
Most lose or misreport git state on a failed read or a race.

## Resuming a killed anchor move discards edits made after the kill

Resuming a killed anchor move discards every uncommitted change under the wired names at both anchors, including changes written after the kill that are not the move's own.

- `AnchorChange.resume` (`internal/fabricengine/anchorchange.go:217-238`) calls `recoverUnlanded` first, and only then `refuseUnsettledMoveSource`.
- `recoverUnlanded` (`anchorchange.go:260-278`) calls `restoreMovePathsToHead` (`internal/fabricengine/destroy.go:2692-2749`) over every wired name under the old and the new anchor.
  That runs `git reset`, `git checkout --` and `git clean -f -d` on those paths, with the gate's dirtiness check declared not applicable,
  because "the move record ... proves the changes under the move's paths are the move's own".
- The record proves that only for the moment of the kill.
  A run record, or any other file a session writes under `<anchor>/_lym` or another wired name between the kill and the re-run, is reset or deleted with no tag and no refusal.
  The refusal that would have caught it, `refuseUnsettledMoveSource`, runs after the restore, so on a resume it always finds the paths clean.
- A fresh move refuses the same dirty source before it acts (`anchorchange.go:160`), so only the resume path loses the work.

Fix: on resume, refuse changes the move record does not account for before restoring, or restore only the paths the move itself rewrote.

## DropLocal resets a branch without re-checking the tip it tagged

`DropLocal` resets a branch to origin's tip without checking that the branch still stands at the tip it tagged, so a commit made in between is dropped untagged.

- `DropLocal` (`internal/fabricengine/destroy.go:2399-2483`) reads each target's tip with `repo.CurrentSHA()` in its planning loop (`destroy.go:2417`).
  It then runs the slow per-target reads: anchor refusal, changed paths, the gate and the untracked list.
- The act loop tags `plan.tip` (`destroy.go:2457`) and then calls `plan.repo.ResetKeep(plan.onto)` (`destroy.go:2479`) with no compare of HEAD against `plan.tip`.
- A commit made on the branch after the plan read its tip is moved off the branch.
  The archive tag does not cover it, so only the reflog keeps it.
  The `commits_dropped` entry lists only the commits the plan saw.
- The takeover's action list runs it (`internal/fabriccore/takeover.go:115`), on a pair whose session may still be committing on this machine.

Fix: reset with an expected old value, or re-read HEAD under the lock and refuse when it moved since the tag.

## keepArchiveTag records tag_created for a tag that already stood

`keepArchiveTag` records `tag_created` for an archive tag that already stood, so the mutation record claims a change that did not happen.

- `keepArchiveTag` (`internal/fabricengine/destroy.go:2502-2528`) creates the tag only when it is absent and errors when it stands on another commit.
  When it already stands on `sha`, no switch arm matches, and execution falls through to `rec.Append(fabriclayout.KindTagCreated, ...)`.
- The package doc (`internal/fabricengine/doc.go:77`) says an entry "is appended right after a primitive changed state, never for a no-op or a refusal".
  `DropLocal`'s doc says the same of its `tag_created` entries.
- A re-run of a takeover's local drop, or any second call for the same tip, reports a tag created again.
  A reader of the mutation record that counts or undoes created tags acts on a tag the call did not make.

Fix: append `KindTagCreated` only in the arm that created the tag.

## An unreadable board tip makes a records pull replay ended runs

When the Bolt checkout's upstream tip cannot be read, a records pull replays the local commits of runs origin already ended instead of setting them aside.

- `weftEndedCandidates` (`internal/fabricengine/pull.go:684-698`) returns no candidates for an error from `boardRepo.UpstreamSHA()` other than `ErrNoUpstream`.
  It logs a warning, "origin's board tip could not be read, so no run origin ended is set aside", and returns `none, nil`.
- Its callers (`pull.go:461`, `pull.go:666`) treat that as "no run has ended on origin" and go on with the replay.
- A local weft commit that touches the records of a run origin ended is then replayed onto the records branch and pushed with it, instead of being set aside under a tag.
  The ended run's records come back on origin.

Fix: return the read error so the pull stops, or keep every candidate's commits aside while the board tip is unknown.

## Prune force-removes a records worktree whose dirtiness probe failed

`lym fabric prune` force-removes a stale pair's records worktree when its dirtiness probe fails, so uncommitted tracked work can be discarded.

- `applyStalePairProtection` (`internal/fabricengine/prune.go:114-124`) sets `candidate.Dirty = err == nil && dirty`: a `git status` that fails reads as clean.
  Its comment justifies this with "git cannot read such a worktree, so it has no tracked work to lose".
  But a transient git failure or a damaged index on a worktree whose files are intact gives the same error.
- `pruneGroups` (`internal/fabriccore/prune.go:194-198`) then emits `ActionWorktreeRemove` with `Force: true` and `Fallback: true`.
  The runner passes `force` to the gate (`internal/fabricengine/destroy.go:1528-1536`), so no later dirtiness check runs, and the fallback removes the directory itself when git declines.
- The records worktree's uncommitted tracked edits are lost without the operator passing `--force`.

Fix: treat a failed probe as protected (dirty) unless `--force` is given.

## fabric remove reads any origin URL error as no origin and removes locally

`lym fabric remove` treats any error reading the origin remote's URL as "no origin remote", so a hub with a damaged git config gets a local-only removal reported as success.

- `reconcileForRemove` (`internal/fabriccli/remove.go:242-253`) returns `OriginReport{Unreachable: true}` for any error from `gitrepo.RemoteURL("origin")`.
- `RemoteURL` (`internal/gitrepo/remote.go:87-103`) wraps `ErrRemoteNotConfigured` only for a missing remote or one with no URL.
  Every other failure, such as a config go-git cannot parse, is a plain error.
- On an unreachable origin the local board decides the verdict.
  The removal skips the origin reconcile, the archive tag push and the remote branch step, drops `--remote` into `remote_skipped_reason`, and exits 0.
  The run's branches on origin stay, while the local pair and its archive tags are gone.

Fix: take the no-origin path only for `errors.Is(err, gitrepo.ErrRemoteNotConfigured)` and fail on any other error.

## PruneLedger deletes an entry that still owes a hand-over

`PruneLedger` deletes a gone worktree's push-ledger entry unless it holds landings, so an owed hand-over or a dropped-landing record on that entry is lost.

- `PruneLedger` (`internal/runpusher/targetreads.go:141-163`) skips an entry only when it holds landings, both in its pre-check and in the `Update` mutate (`found && len(current.Landings) > 0`).
- An entry also carries `HandOvers`, `Dropped` and `HeldRecords`.
  `settleLandingOwedElsewhere` and `dropLanding` (`internal/runpusher/parent.go:313-331`) remove the landing and leave exactly such a hand-over or dropped tip behind on the entry.
- When that worktree goes before the hand-over is paid, the next prune deletes the entry.
  The owed hand-over to the other machine is forgotten with no notice.
- The `worktreeGone` check is read from the `List` snapshot and is not re-checked inside `Update`.
  A worktree recreated under the same path between the two also has its fresh entry, with `PushNow` and `FirstOwed`, deleted.

Fix: keep any entry with hand-overs, dropped tips or held records, and re-check the worktree under the ledger lock.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - anchor-resume-refuses-unstaged-move-leftovers (class design, severity MEDIUM, open in rounds 1)
  - board-tip-test-row-passes-for-other-reason (class design, severity MEDIUM, open in rounds 1)
  - killed-anchor-move-resume-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
