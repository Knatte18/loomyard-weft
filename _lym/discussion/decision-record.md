## Goal

```markdown
## Seen

Intake imports an issue an outsider wrote to as a normal note marked `outsider_text`.
Triage, the sweep and tidy then skip that note, so it sits on the board with no run and no line telling anyone why.
On 2026-12-15 issues #462, #463 and #464 landed this way: written by a second account of the operator's,
not the hub's own token, and the orch found them only when the operator asked why triage had not started.

## Idea

Stop an outsider's issue at intake, before it reaches the board.
The intake agent leaves such an issue open on GitHub, imports nothing from it, and reports it in its report and its `[dobby intake]` line as waiting for the operator's vetting.
Only after the operator vets it does it come onto the board, as an ordinary note that triage covers.
The board then holds no entry that triage silently skips for outsider text.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - F6 (class decision, severity LOW, open in rounds 1)
  - orch-not-sent-to-role-intake-for-waiting-issue (class design, severity MEDIUM, open in rounds 1)
  - vetting-covers-unread-comments (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-708318 -->
- Ruled by arbiter on 2026-12-15, on finding F3, at round 1 at Code-Bouncer of run intake-outsider-before-board: Accept the gap: a vetted import carries the issue as its own fresh read finds it, a comment added after the operator's reading included, as the change description says; a comment count would still miss an edited body or comment, and would bind nothing when the orch, not the operator, supplies it.
<!-- /lym:ruling arbiter-r1-708318 -->

<!-- lym:ruling arbiter-r1-c36c41 -->
- Ruled by arbiter on 2026-12-15, on finding F6, at round 1 at Code-Bouncer of run intake-outsider-before-board: Accept the gap for older entries: the board entry asks to stop outsider issues at intake, so an entry an older build marked \`outsider_text\` keeps its mark and triage still skips it, as the change description says; the live board file holds one such entry now, a task in landing and no note.
<!-- /lym:ruling arbiter-r1-c36c41 -->

<!-- lym:ruling parent-d387b8 -->
- Ruled by parent on 2026-12-15, on finding F3: In scope: bind the vetting to what was read. The import payload carries the number of comments the operator vetted, and intakeImport refuses when the fresh read's comment count differs, naming the new comments. Why: the entry's aim is that only vetted text reaches the board; a comment added after vetting is the likely way in. Edits of the body or an old comment stay unseen, accepted as a known gap.
<!-- /lym:ruling parent-d387b8 -->

<!-- lym:ruling parent-450d63 -->
- Ruled by parent on 2026-12-15, on finding F6: Accept the gap: entries an older build marked stay marked. Why: this hub's board holds no marked note, only two tasks already in runs, and a clearing path fights replay's sticky merge for no live case.
<!-- /lym:ruling parent-450d63 -->
