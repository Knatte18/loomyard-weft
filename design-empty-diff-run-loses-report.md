# A darn run with an empty diff ends done and loses a report kept only in its change description

`empty-diff-run-loses-report` · Task · bug, darn, landing · running · Code-Burler-Review

Imported from [issue #406](https://github.com/Knatte18/loomyard/issues/406).

Seen: a darn run with profile docs, for a profiling study, wrote its whole report into its change description and committed no file. With an empty diff, PR-Review and Finalize passed without a pull request, the run ended done, and the report survived only in the records worktree's _lym/landing/summary.md, which Worktree-Teardown deletes. The parent received a PR-Review row-reached notice but no landing notice or warning. Workaround: the orch copied summary.md out before teardown and filed it on the board. Expected: a run whose diff is empty at Describe or PR-Review halts for the parent, or at least mails the parent that nothing lands, so a report kept only in the description is not lost; a bench or study run's report should land as a file.