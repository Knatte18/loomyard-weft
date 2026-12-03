The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/gatecli/doc.go:51: wrapped break: // A tier with `diff_only: true` that a key of scope `all` would run whole runs, under the `go` scoper,
internal/gatecli/doc.go:52: line length: // over the impacted set of the diff from the merge base with the parent branch, and over nothing when that diff is inert-only.
internal/gatecli/scope.go:650: wrapped break: // narrowDiffOnlyTiers returns sc with each kept tier that sets diff_only, and that sc runs whole,
internal/gatecli/scope.go:655: wrapped break: // A worktree with no parent branch, an unreadable merge base and a set that falls back leave the tiers whole,
internal/prreview/review_realgithub_test.go:50: line length: // The pair stands on the head branch at the tip GitHub serves, the record names the pull request, and the agent opens in the pair.
