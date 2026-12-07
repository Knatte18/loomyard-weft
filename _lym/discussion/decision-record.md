## Goal

```markdown
## Seen (orch, 2026-12-06)

- lym drives tmux by single commands, such as `new-window`, `send-keys` and `capture-pane`, and reads panes by asking tmux; it never uses tmux control mode (`tmux -C`/`-CC`).
- Control mode streams events as they happen: output in a pane, a pane closing, a window change.

## Work

- Count from the code which tmux calls lym makes on a timer, such as for idle and stall detection, and at what interval per strand.
- Measure what they cost with one tmux-tier test written for the study: a hub server with 4 strands, polled as lym polls for 60 s,
  against one control-mode client reading the same events for 60 s; 2 runs of each, 4 runs in all.
- Find out from psmux's own documentation and source whether psmux supports control mode, and how far
  (`internal/reedengine/doc.go` names psmux as the Windows multiplexer); no Windows run.
- The report says whether a control-mode client per hub server would pay, and what a graphical front end drawing panes from its events would need.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - name-repair-process-count (class design, severity MEDIUM, open in rounds 1)
  - set-hook-unused-claim (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
