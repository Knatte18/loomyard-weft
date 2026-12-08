# Read run reports from origin's archive tags

`git-repo-compact-followup-6c90cf` · Task · enhancement, report, fabric · running · Code-Burler-Review

Housekeeping now drops local archive tags past fabric.archive_tag_retention_days once origin holds them,
and reportengine and gatecli's readSlugFixers read local archive tags only, so a run older than the
retention leaves every lym report. The run accepted that gap; reading origin's archive tags, fetched on
demand, would bring older runs back into reports.

The arbiter of run git-repo-compaction left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept that run reports cover only the local archive-tag retention window; the fixer adds a sentence saying so to internal/reportengine/doc.go's run-unit section and rewrites PATTERN-pair-remote's `lym report landed` sentence to match.
