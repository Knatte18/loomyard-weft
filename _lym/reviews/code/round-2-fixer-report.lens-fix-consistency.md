```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change set (dee4b3eb6 and the `_lym/landing/summary.md` edit) for agreement with its surroundings.

1. **LOW**: the `unreadBeamText` doc comment in `internal/boardengine/beammodes.go`, left unchanged.
   - Summary: its claim about unread beam rows is now false.
   - Evidence: it says "unreadBeamText stands in each Settings cell of an open beam whose settings were not read". The new `settingsSection` appends `hubMaxRuns` to every row, so that beam's last cell holds the hub value or `not read`, never `unreadBeamText`. The new `settingsSection` comment says "a beam not read on this machine included". The matching `doc.go` sentence, "An open beam the reader leaves out reads as not read on this machine", also does not except the hub cell.

2. **LOW**: `internal/boardengine/doc.go`, the changed sentence "A row shows autonomy, …, max runs and the hub's max runs."
   - Summary: the new row item does not follow the bold/italic rule stated a few lines below it.
   - Evidence: `doc.go` says "A setting is bold when the project sets it itself. Otherwise it is italic with the place it inherits from: a project, the hub-wide default or this machine's config." The new cell is a plain `codeSpan(b.modes.Hub.MaxRuns.Value)`, neither bold nor italic and with no source, while the sentence above now lists it among a row's settings.

I found no other stale twin. The `docs/overview.md` sentence, the `hubSettingsLine` and `settingsSection` comments and the summary's README bullet agree with the code. The summary's removed design decision leaves no reference behind.

Tool calls: none.
