```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each review proposal that was carried out as proposed (the fix-proposal lens).

no findings

I tried to break each proposal and could not build a failing case:

- **F1:** `pausedPaneError` keeps the busy-pane check first. The only reader of kind `paused` is `childSpawnError` (`internal/battencli/wire.go:550`), and it treats this refusal the same as the entry-check one.
- **F2:** the two new rows test the field set both ways against literal expectations.
- **F3:** the sentence about an older build keeping unknown keys agrees with the "Unknown keys" section of `internal/state/doc.go`.
- **F4:** `paused`, `failed` and `blocked` still behave as the package doc says. Only unnamed states changed.
- **F5:** the one same-stop case where the mark disappears is a later `WriteFailedStop`. That failure was not caused by a pause, so dropping the hand-back is right. The two fixtures that gained `PauseRefusal: true` stand for real pause refusals.
- **F6:** each of the three rows writes over a seeded `pause` value, so removing that write's clear would fail the row.
- **F7:** the overview sentence matches what `start`, `resume` and `childSpawnError` do.

Tool calls (1 of 6):
- Grep of `internal/state` for unknown-key handling, and of `internal/` for readers of the pause kind and mark: my context had neither the state package nor a full list of readers.
