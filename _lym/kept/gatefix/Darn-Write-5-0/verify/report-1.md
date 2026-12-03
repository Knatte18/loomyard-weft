The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/loomcli/projectrecord_integration_test.go:70: wrapped break: // TestBeamHub_DecisionSeamsAndTheProjectRecordCommit drives the beam-side decision seams and the project record commit
internal/loomcli/projectrecord_integration_test.go:135: wrapped break: // requireProjectRecordCommitted commits the project record of the beam and fails unless it reads back from HEAD,
internal/loomcli/runshub_helper_test.go:1: line length: // runshub_helper_test.go builds the parent fixture of the landing tests from hub templates that already hold its runs' pairs.
internal/loomcli/runshub_helper_test.go:57: wrapped break: // newRunsFixture returns a parent fixture holding a run per slug under the prime,
