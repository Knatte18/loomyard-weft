The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/beamcli/dobbyintake_integration_test.go:27: line length: // TestHubIntakeDeps_ReadsTheBoard drives the intake seams of a prime set to full over a board holding every kind of entry.
