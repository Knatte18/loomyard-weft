```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens report on the plan.

- **LOW**, Card 1, the turn-end file. The card's Intent rewrites the comment above `geometry.go`'s file-name constants, but no target or glyph names it.
  - Evidence: the comment sits at `internal/slackengine/geometry.go:16` ("keeps only the forwarding file and the turn-end files there"), outside the span of `internal/slackengine#TurnEndsDirName` (35-36), which is the only target the card lists in that file.
  - Fix: if that line is the doc comment of a const block, name that block's glyph. If it is free-standing, the file self glyph `internal/slackengine/geometry.go` is the target. Listing both the file and the deleted `TurnEndsDirName` may trip `redundant-file-target`, so check that with `lym loom validate-plan --overlay`.

Nothing else turned up that a change forces and no card lists:
- Every user of the members card 1 deletes is already a card 1 target: `TurnEndPath`, `ReadTurnEnd`, `WriteTurnEnd`, `TurnEndsDirName`, `RecordsRead` and `hookActionNoAnswer`.
- The `"no-answer"` rows sit only inside `TestReplyHookUnderAutonomyPostsOnlyAnAnswerToTheOperator` (`hook_test.go:209-215`), which card 1 deletes.
- `TurnReply` has no production reader outside creel.
- No ratchet entry covers a card 1 file: `hook.go` 311 lines, `wiring.go` 632, `outbound.go` 506, `log.go` 102.
- `outbound.postMessages` (`outbound.go:179-239`) does enclose the refusal branch at 212.
- `bouncer-template-escalation.md` holds no level wording that card 9 would need to change.

Tool calls:
1. grep for users of the turn-end file, `RecordsRead` and the no-answer action, to see who else card 1's deletions reach.
2. grep of `fileLengthRatchet` plus `wc -l` on card 1's files, to see whether a shrinking file is in the ratchet.
3. `lym quarry resolve` on card 1's slackengine, slackcli and creelengine glyphs and their spans, which the pre-read hadn't checked.
4. grep of doc.go files and contracts for docs naming the removed members, and for `TurnReply` readers.
5. grep of `bouncer-template-escalation.md`, which an earlier hit said holds the escalation wording card 9 rewords.
