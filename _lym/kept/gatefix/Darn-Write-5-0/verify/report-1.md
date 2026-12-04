The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/landingshed/verifygate.go:401: wrapped break: // rerunTestFailure runs the failed tests of the failed verify first once more on the same head,
internal/landingshed/verifygate.go:450: line length: // It reports false when the report names any other failure, and when the call cannot be rendered, which it logs for producer.
