The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/battencli/testmain_integration_test.go:3: wrapped break: // The binary also runs under tmux isolation through tmuxkit.Main,
