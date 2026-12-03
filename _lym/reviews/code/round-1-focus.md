---
round: 1
focus:
  - "Lock holds around appends: for every caller of Recorder.Append, AppendReplayLosses, RecordIntakeClose and AppendHeld, settle whether the board write lock is held or free as the call assumes, on error and rollback paths too."
  - "The effect of the new event commit on code that reads or moves Bolt HEAD: in pushOwnerCommit, SetOwners, writePushed, commitBoardWriteAndPush, claim-refusal handling, the post-push re-read and syncBoard's progress loop, settle whether an extra local commit or an unpushed state changes any outcome, undo or termination."
  - "Replay-loss delivery (D9's replay-loss bullet with F22): enumerate every pull and push the record names and every return path of each, deferred, skipped, refused and failed ones included, and settle whether each loss is appended exactly once and before a failed push's error returns."
  - "Mutations.TakeReplayLosses and recordReplayLosses: settle whether any replay path records into a recorder nobody takes from, records the same loss twice across retries, or shares a recorder across goroutines."
  - "hubevents.Replayer.Apply: settle the merge when a diverged commit prunes, creates or deletes the record, mixes it with board files in one whole-tree sync commit, or meets undecodable or unterminated lines, and when a chain of local commits replays one by one."
  - "CommitPathsHeld and Recorder.write: settle behaviour when the record is ignored, untracked, left dirty by BOARD_SKIP_GIT or a failed commit, or the Bolt is mid-replay or diverged, and whether a dirty record can make later pulls skip."
  - "Pruning and retention: settle the age rule against D8, how report.event_retention_days resolves from the Bolt directory, and what an invalid or old report.yaml does to appends and to other readers of the report config."
  - "boardWriteDraft: settle whether every committed write through the write section yields one event with the correct net change, including rename with other edits, merge with removals, reorder-only and record-file writes, intake import and fold, writes that render or roll back, and no-op writes."
  - "The why key and actor: compare the writing board verbs and payload shapes (bare string, nested task objects, merge's set_status, upsert with record-file) with where why is accepted and carried, and settle whether the actor is right for dobby, lym programs and the detached sync child."
  - "Intake close (D9): settle which close paths record an event, including partial failure of the comment and close, and strand versus operator callers."
  - "Replayer registration: settle whether every process that registers the board's replayer also registers hubevents.Replayer, test kits and child entry points included."
  - "Changed tests at the review base (boardcli, boardengine integration, reportconfig): settle whether any assertion was removed or loosened, and whether the new tests catch the guarded behaviours, replay-loss appends among them."
  - "Repository rules and prose: check the docs PATTERN.md names for these kinds of change, the declared PATTERN-hub-events entry against the landed line, the changed boardcli help and doc text against scope, and the change description's claims and Merge danger blast radius against the diff."
---

Seed focus for round 1. No finding has been judged; each entry is a question for the reviewer to settle.
