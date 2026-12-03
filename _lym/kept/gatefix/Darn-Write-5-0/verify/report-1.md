The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/fabriccli/addreconcile_integration_test.go:1: wrapped break: // addreconcile_integration_test.go drives the fabric CLI's `add --parent`, `add --adopt-local`,
internal/fabriccli/addreconcile_integration_test.go:3: wrapped break: // It covers pairs forked from a pair or adopted from a local branch,
internal/fabriccli/anchor_integration_test.go:59: wrapped break: // one where pairs move and a child forks across its parent's move,
internal/fabriccli/cli_test.go:101: line length: // TestCommand_CloneAndReconcileOverAClonedHub clones one local two-repo fixture through the CLI and reconciles the result.
internal/fabriccli/cli_test.go:270: line length: // The failure is set at the hub-wide heal: each row commits the deletion of the board's landing config, so the heal seeds it again.
internal/fabriccli/pushsyncstatus_integration_test.go:2: wrapped break: // It covers the idle interval `sync-status` prints, the failed-push records `status` prints,
internal/fabriccli/pushsyncstatus_integration_test.go:145: wrapped break: // The add verb's own pair push runs in the foreground here (see testmain_test.go),
internal/fabriccore/removal.go:114: wrapped break: // OwnBySuffix reports that WarpBranch counts as the slug's own only by ending in "/" and the slug,
internal/fabricengine/broadflows_test.go:173: wrapped break: // and the colleague's branch stays on origin, also when that branch ends in "/" and the slug
internal/fabricengine/pairbranch.go:251: line length: // originOwnBranch returns the first of slug's pair names whose task or records branch origin holds, or "" when it holds none.
internal/fabricengine/remove.go:58: wrapped break: // A branch ending in "/" and the slug, with no pair name left locally, counts as the pair's own
internal/fabricengine/remove.go:478: wrapped break: // With no pair name left locally, a branch naming the slug under another prefix is its own too, marked as own by suffix alone,
internal/fabricengine/remove.go:478: line length: // With no pair name left locally, a branch naming the slug under another prefix is its own too, marked as own by suffix alone,
internal/pairteardown/handover_integration_test.go:450: wrapped break: // Two flows cover a push of the prime's records that meets takeovers, each over a hub of its own,
internal/pairteardown/leftover_integration_test.go:141: line length: // requireRefused fails the test unless the removal of slug failed with an error holding wantErr and left the pair standing with no archive tag.
internal/pairteardown/leftover_integration_test.go:210: line length: // Neither removal pushes a branch or an archive tag to origin, and RemoveReviewPair refuses a pair the record does not name.
internal/pairteardown/removalseams_integration_test.go:24: line length: // The cancelled-record steps pin that only a cancelled record is deleted and that a tracked record's removal is committed.
internal/pairteardown/runread_integration_test.go:3: line length: // runread_integration_test.go pins that ReadRun, ReadRunPulled and a RunListing read a run's state from tracked records alone, on real hub pairs.
