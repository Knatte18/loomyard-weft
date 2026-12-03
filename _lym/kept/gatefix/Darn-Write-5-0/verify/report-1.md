The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/landingshed/finalize_batch.go:41: wrapped break: // A run whose owner process is gone, that a pause covers, or whose task branch is off the head its entry names
internal/landingshed/finalize_batch.go:182: wrapped break: // chainBisection narrows a chain of landing commits, whose whole failed the batch gate,
internal/landingshed/finalize_batch_test.go:1: wrapped break: // finalize_batch_test.go covers the rules that take queued runs into a landing batch, leave one out of it,
