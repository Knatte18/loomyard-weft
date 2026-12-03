The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/orchcli/doc.go:27: wrapped break: // `stop` records the session's run as interrupted before it removes the strand,
internal/orchcli/stop.go:96: line length: // so no orphan sweep removes the run's directory, whose record names the account the next start resumes the session under.
internal/shuttleengine/doc.go:145: wrapped break: // Runner.RecordInterruptedStop records such a stop and leaves the strand to its caller,
internal/shuttleengine/stop_test.go:252: line length: // TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep pins that a stop recorded as interrupted leaves the strand alone,
