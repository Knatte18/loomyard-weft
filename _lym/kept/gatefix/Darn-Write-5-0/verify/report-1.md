The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/reportcli/doc.go:10: line length: //   - `lym report digest [--since <time|duration>] [--format json|markdown]`, a span of the hub's event record grouped by entry.
internal/reportcli/doc.go:25: line length: // `digest` takes its `--since` as an RFC 3339 time or a positive duration back from now, such as `8h`, and defaults to `12h`.
internal/reportengine/digest.go:20: wrapped break: // A severe halt, a held run, a beam ready to merge and a split ready for approval each wait
internal/reportengine/digest.go:46: wrapped break: // Handle, Slug and Title are empty for the group of events with no entry,
internal/reportengine/digest.go:75: line length: // BoardTasks returns the board's entries at the snapshot's board tip; a tip holding no board, or one that does not parse, holds none.
internal/reportengine/digest.go:82: wrapped break: // In each group a landing lands, a halt or severe post halts,
internal/reportengine/digest.go:152: line length: // add files event into the group's part its kind and why pick; open reports whether the event's entry is still open on the board.
internal/reportengine/digestmarkdown.go:14: wrapped break: // RenderDigestMarkdown renders d as markdown: a note when the span reaches back before the record,
internal/reportengine/doc.go:234: wrapped break: // the latest Slack post per wait, such as a severe halt, a held run or a beam ready to merge,
