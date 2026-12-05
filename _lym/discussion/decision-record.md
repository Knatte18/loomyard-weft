## Goal

```markdown
## Seen (board tidy 20261205T182936Z)

`TestRecordings_RealTmux/session-ends` (tier2, `internal/testkit/tmuxrec`) failed in the landing gate of `orch-resume-skips-role-inject` (`0312ee037`), and passed on a second run of the same head.

## Idea

Find what the case races with and make it hold, or say why it cannot.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): No test seam: the race lives in the test scenario's own poll

Decision: The fix (542f3932d) changes only internal/testkit/tmuxrec/scenarios_test.go: the session-ends poll stops only when the pane listing and reed's status both read the strand dead. No red-first test is added.

Rationale: The bug is in the test file itself, so a red-first run on the base would run the fixed scenario and pass; showing the race needs real tmux timing, and a hand-made recording would be a rebuilt stand-in.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
