The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/beamcli/dobbyintake_realgithub_test.go:1: wrapped break: // dobbyintake_realgithub_test.go drives the intake's listing of unrecorded open issues
internal/beamcli/dobbyintake_realgithub_test.go:22: wrapped break: // TestUnrecordedOpenIssuesOf_RealGitHub lists the open issues of the repository the constants name
internal/hubissues/hubissues_realgithub_test.go:3: wrapped break: // It needs the network; a GitHub token in GH_TOKEN or GITHUB_TOKEN is used when set,
internal/hubissues/hubissues_realgithub_test.go:57: wrapped break: // Each fetched pull request carries its number, state, pull request mark, URL, title, author and creation time,
