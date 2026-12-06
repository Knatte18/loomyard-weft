---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Card 3 moves Store.Forward to a new forward.go, and moves LogFilter, Store.Log, LogEntry and LogEntry.TypesInject together to a new log.go, in place of the proposed single file for Forward and LogEntry, which would join two unrelated concepts in one file. Card 3 removes fold.go's ratchet entry rather than leaving it for card 4: the LogEntry move takes fold.go from 1004 lines to about 950, and the guard's ListedShrankToCap row (cmd/lym/filelength_test.go) refuses an entry for a file at or under the 1000-line cap. So card 4 gets no fileLengthRatchet edit. Instead it puts its event folds in new pool.applyMarked and pool.applyFellBack in a new fallback.go beside MarkHeld, SetFallbackAfter and fallBackLocked, so fold.go stays under the cap. Card 10 and card 6 are fixed as proposed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Store.Log's id filter (internal/creelengine/verbs.go:1164) never matches a reply's ReplyTo, and the journal has no replied event, so 'replied' cannot be read from Log filtered by the original's id. Card 9 drops a reply on an unanswered, expired or aged event on the original. It states that no reply other than the relay's own can reach an original the module still holds, because creel takes a reply only from the holder (verbs.go:343). The not-yours refusal is dropped as proposed."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report — plan, round 1

Every finding's premise held against the code.
`lym loom validate-plan` answers `ok: true` after every change, and reports informational findings only.

## Changes

- **F1** (fixed differently):
  - Card 3 gains a `**Move:**` group for `Store.Forward`, `LogFilter`, `Store.Log`, `LogEntry` and `LogEntry.TypesInject`, and an Edit of `cmd/lym#fileLengthRatchet`.
    Its Intent sends `Store.Forward` to a new `forward.go` and the log view to a new `log.go`, and puts `Store.SettleUnanswered` in `chase.go`.
    `verbs.go`'s ratchet entry is lowered to its final count, and `fold.go`'s entry is removed once that file is under the cap.
  - Card 4 creates `pool.applyMarked` and `pool.applyFellBack`, and puts them with `MarkHeld`, `SetFallbackAfter` and `fallBackLocked` in a new `fallback.go`.
    Its Intent says `fold.go` stays at or under the cap.
  - Card 10 gains a `**Move:**` group for the three push-summary functions, which go to a new `dobbypushsummary.go`, and an Edit of `fileLengthRatchet`.
    Its Intent puts `dobbyAutonomy`, `handRunLine` and `handDobbyLine` in a new `dobbyautonomy.go`.
  - Card 6's Intent keeps `creelcli/cli.go` at or under the cap.
  - Each card's line counts are estimates and remain unverified, as the review notes.
- **F2**: in card 7, `KindLanding`, its stencil and its embed variable become `KindNotice`, `autonomy-kind-notice.md` and `AutonomyKindNotice`.
  Card 7's Intent defines a notice as any `Deps.Notice` line and maps it to no row.
  Card 10 wraps `Notice` as kind notice.
  Card 9 named no landing kind, so it needed no change.
- **F3**: card 5's `RunPostReceiver` returns no error.
  A failure of `PrimeName`, `ReadOriginFor`, `ParentOf` or `DobbyGeometry` answers the orch with one `logger.Debug` line.
  The test gains the pair `n` under the beam `nb`, whose directory is removed after the hub is built; it resolves to the orch with no fallback.
  Card 6 handled no error from the rule, so it needed no change.
- **F4** (fixed differently): card 9's relay reads `Log` by the original's id before `Reply`, and drops the reply on an `unanswered`, `expired` or `aged` event.
- **F5**: card 3 edits `Store.AwaitsReply` and `Store.OpenQuestions`, and its Intent says what their comments now say.
- **F6**: card 3 edits `Store.noticeUnansweredLocked` to give `holder-settled` the why text `was settled unanswered by its holder`.
  `TestStore_SettleUnanswered` checks that the asker's notice holds that text.
- **F7**: card 10 edits `GateHoldDeps` and `dobbyengine/doc.go`, and no longer lists `doc.go` under Uses.
  The seam comment list gains `GateHoldDeps.Post`.
  The doc's definition of "the nearest live orch" and its `Deps.Notice`, `Triage.Post` and knock-off `Orch` passages say that the hub wiring hands each line to the module.
- **F8**: card 10's Intent rewrites the comments above `RunWatch.Post` and the knock-off `Orch`.
- **F9**: card 10's Intent states the Direct-line double route and accepts it.
- **F10**: card 2 moves `pattern/PATTERN-lym-files.md` from Extends to Edit.
- **F11**: card 9 drops "runs step 2 this tick" from the CREEL notice branch.
- Card 3's and card 10's ImpactSummary lines describe the moves.

No test code was added or changed, since the target is a plan, so nothing was red-checked.

## Self-check

- fix-consistency, LOW: card 3's ImpactSummary was stale after the moves. Fixed as proposed.
- fix-claims: no findings.
- fix-proposal, MEDIUM: card 9's relay could not see a reply through `Log` filtered by the original's id. Fixed differently: it now reads the `unanswered`, `expired` and `aged` events, and states why no other reply can reach an original the module still holds. The proposed filter on `ReplyTo` was not added, because no case needs it.
- fix-proposal, MEDIUM, merged with fix-affected-set, LOW: `dobbyengine/doc.go`'s definition of "the nearest live orch" went stale. Fixed as proposed: card 10 rewrites the definition, which covers every passage that uses the term.

## Disputed

None.

## Deferred

None.

## Rulings

None.
