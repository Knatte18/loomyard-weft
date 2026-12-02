The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/shuttleengine/claudeengine/statusline.go:54: line length: // sessionKind returns the kind of session a launch records from its row name rowName, its role and its agents.yaml role configRole.
