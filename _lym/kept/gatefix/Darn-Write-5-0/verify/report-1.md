The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/battencli/wire.go:527: line length: // An output carrying the late-driver refusal (kind shedrun.StartDriverStartingKind) also wraps battenshed.ErrChildDriverStarting.
internal/battenshed/deps.go:176: wrapped break: // A bootstrap refused because its driver is alive but has not taken its driver lock returns an error wrapping
internal/battenshed/innerrun_test.go:707: wrapped break: // TestInnerRun_LateDriverIsAdoptedOnALaterCall walks a bootstrap that gave up waiting for its driver's lock
