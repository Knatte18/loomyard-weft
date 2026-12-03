The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/testkit/tmuxrec/tmuxrec.go:203: wrapped break: // A failed write names the host it ran on,
