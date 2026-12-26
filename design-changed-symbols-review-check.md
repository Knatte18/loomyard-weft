# Check whether a list of changed symbols would have caught missed defects

`changed-symbols-review-check` · Task · research, burler, quarry · starting · Worktree-Create

`docs/research/quarry/tsa-quarry-2026-10-24/report.md` proposes that a review prompt list the symbols the diff changes. Nobody has shown that it helps.

1. Find defects that a landed run's reviewers missed and a later fix corrected, up to about 20, from bug entries, `Root-Cause` trailers and fix commits of the last two months.
2. For each, read the diff the reviewers had, and judge whether a list of its changed symbols, with where each is used, would have pointed at the defect.
3. Answer yes or no to building it. Yes needs several clear cases, not one.

Build nothing, and spend no paid bench: this is a reading of records.
Put the conclusion in the report's `outcome`. On a yes, file one note with the smallest change that gives it.
