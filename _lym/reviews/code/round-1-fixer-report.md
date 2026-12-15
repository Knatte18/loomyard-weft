---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

All five findings are fixed in one commit, `845669be4`, because their changes share `internal/orchengine/watcher_replies.go` and its test.
`lym gate test --guards ./internal/orchengine ./internal/orchcli` passed after the last edit: tier0 810 passed, 0 failed, 21 skipped, and the guard and vet steps passed.
`lym loom lint-comments` and `lym loom validate-description` report ok.

## Changes

- **F1.** The `Creel` interface in `internal/orchengine/creel.go` gains `MailWithdrawn(id int64) (bool, error)`.
  `creelSeam.MailWithdrawn` in `internal/orchcli/creelseam.go` reads the journal for the id through `withdrawnOf`.
  It answers true for an `undelivered` entry with `creelengine.WithdrawnReason`, and `eventUndelivered` is added beside the other event constants.
  The new `withdrawUnreadRefusal` in `watcher_replies.go` asks `MailWithdrawn` when the withdraw answer does not list the refusal.
  A failed call saves the resume-line flag first, then goes through `creelFailed` and holds.
  Both fakes implement the method.
  The watcher fake answers `withdrawnPosts[id]` and gains a scripted `withdrawlost` failure that answers an error after the withdraw took effect.
  The doc sentence on settling now reads "One that creel did not remove is being read".
  Tests are rows of `TestWatcher_DeferRefusalAndNoteGate` (`Clear_` and `Compact_LostWithdrawAnswerStillPassesTheGate`) and the withdrawn fold in `TestCreelSeam_FoldsTheJournal`.
- **F2.** `tickHandoff` calls the new `abortHandoff` on the question abort and the timeout abort, replacing two `toIdle` calls line for line.
  `abortHandoff` withdraws an unread refusal through `withdrawUnreadRefusal`, which both it and `settleDeferRefusal` use, and clears a withdrawn resume line.
  A failed creel call keeps the phase, so the next tick retries.
  A refusal creel did not remove does not hold the abort.
  `watcher.go` keeps 1153 lines, so the ratchet entry is unchanged.
  Rows: `Clear_` and `Compact_` with `QuestionAbort` and `TimeoutAbort` `WithdrawsTheUnreadRefusal`, each asserting idle, the abort reason and the refusal's id in `withdrawnPosts`.
- **F3.** The new `clearAndSaveWithdrawnResumeLine` saves when the clear unset the flag.
  `settleDeferRefusal` uses it on the path that answers false and on the branch where the refusal has been read.
- **F4.** The `settleDeferRefusal` doc comment, the test comment above the `defer turn` event and the `Note gate` bullet of `_lym/landing/summary.md` name a turn end recorded before the read.
  The summary also names the journal read for a lost withdraw answer and the withdraw on abort, and the validator accepts it.
- **F5.** `assertRefusals` drops the `` `defer` was refused `` entry, keeps the note path and the template path, and requires each refusal to differ from the note request.
  The commit carries a `Loosened-Check` line for it.

Red-checks, each run through `lym gate test --tier 0 ./internal/orchengine ./internal/orchcli -- -run 'TestWatcher_DeferRefusal|TestCreelSeam_FoldsTheJournal'` with the four breaks in place at once:

- `TestCreelSeam_FoldsTheJournal` withdrawn row failed with `MailWithdrawn(7) = false; want true`, with `withdrawnOf` matching the wrong event name.
- Both `LostWithdrawAnswerStillPassesTheGate` rows failed, holding the gate, with the `MailWithdrawn` fallback switched off.
- All four `AbortWithdrawsTheUnreadRefusal` rows failed with an empty `withdrawnPosts`, with the abort's withdraw switched off.
- `assertRefusals` failed in every watcher test that posts a refusal, with `postDeferRefusal` rendering the note request: `refusal ... repeats the note request`.

Each break was restored by editing the text back; `git grep` finds no break text and the gate passed afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW: a refusal whose post succeeded but whose id was never adopted keeps `Pending` set with `RequestID` still the note request, so `abortHandoff` withdraws nothing and the unread refusal stays in the orch's mail.
  Deferred: the review's own fix excludes it, and closing it needs a decision on holding the abort until the pending post is adopted, whose tick order I did not verify.

## Disputed

None.

## Deferred

None of the review's findings.
The fix-proposal LOW above is deferred as named in the self-check: the parent decides whether the abort should wait for the pending refusal's adoption.

## Rulings

None.
