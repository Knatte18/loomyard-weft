```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set (the scribe section of `_lym/landing/summary.md`) for agreement with its surroundings.

Unchecked finding sets: none.

no findings

- The one live place that claimed every session has the reminder off is the scribe section, now corrected. `_lym/landing/summary-20261223T142143Z.md` still has the old heading, but it is a dated copy, not the description being landed.
- The package doc (`internal/shuttleengine/claudeengine/doc.go:336`) and the comments in `command.go` speak only of the launch, resume and open lines, so they agree with the new text.

Tool calls:
1. One Bash search for reminder mentions, the `doc.go` passage and other process spawn sites: my context lacked the other places that mention the reminder.
