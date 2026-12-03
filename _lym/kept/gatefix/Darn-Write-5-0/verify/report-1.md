The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

cmd/lym/researchpreamble_test.go:100: line length: // parseResearchPreamble returns the preamble of report: a yaml fence that is the first non-blank line after the `# ` title.
cmd/lym/researchpreamble_test.go:175: line length: // researchOutcomeDisagreement returns why an index entry's outcome disagrees with status, its report's status, or "" when it agrees.
cmd/lym/researchpreamble_test.go:176: line length: // The outcome of an open, declined or superseded study opens with that status; an acted-on study's opens with none of them.
cmd/lym/researchpreamble_test.go:188: wrapped break: // researchPreambleFailures returns one sorted failure line per break of `PATTERN-research-preamble`
cmd/lym/researchpreamble_test.go:227: wrapped break: // It fails for a report with no preamble right under its title, a missing or malformed field, or a status outside the four,
cmd/lym/researchpreamble_test.go:227: line length: // It fails for a report with no preamble right under its title, a missing or malformed field, or a status outside the four,
cmd/lym/researchpreamble_test.go:228: wrapped break: // for a declined study that does not say why or a superseded one that links no successor,
internal/darnengine/doc.go:31: wrapped break: // With `darn.report_dir` set, the writer commits the task's report under it,
internal/darnengine/spec.go:38: line length: // reportIndexName is the file name of the index in the report directory, which defines the preamble every report opens with.
internal/darnengine/spec.go:103: wrapped break: // With cfg.ReportDir set, a passage after the step has the writer commit the task's report under that directory,
internal/runprofile/doc.go:29: line length: // an Opus writer commits the study's report under `docs/research`, opening with the preamble that directory's index defines.
internal/runprofile/runprofile.go:51: line length: // DocsProfile names the template's darn-only profile for documentation changes and config value edits that write no report.
internal/runprofile/runprofile_test.go:232: wrapped break: // Each has one solo Code round with its hard cap, an Opus medium reviewer, and drift scope off,
