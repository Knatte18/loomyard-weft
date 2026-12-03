The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/shuttleengine/run_test.go:2843: line length: // When notice is non-empty, it is sent through Run.Send from a goroutine that starts as the re-prompt types its first key,
internal/shuttleengine/run_test.go:2867: line length: // A notice that never started leaves the step free to end the turn, so a broken re-prompt fails the assertions instead of hanging.
