# Settle the oldest studies that still stand open

`open-studies-monthly-202612` · Task · enhancement, docs · running · Code-Burler-Review

Reports under `docs/research/` whose `status` is `open` hold results nobody has said yes or no to.

1. Take the ten oldest open reports, leaving out those an open board entry already names.
2. For each, read its proposals and check in the code, the git history and the board what became of them.
3. Where all of it has landed, was turned down or lost its subject, set `status` and `outcome` in the report, naming the commit or entry that shows it.
4. Where a choice is left, leave the status open. Gather these choices in one board note of type `user`: per report one or two plain sentences on what it found, the choice, and a recommendation. File no note when none is left.

Change only the reports' `status` and `outcome`, and make no task of a proposal.
