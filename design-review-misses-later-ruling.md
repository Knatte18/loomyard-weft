# Review round asks for a build that a later decision ruling rejected

`review-misses-later-ruling` · Task · bug, burler, loom

Depends on: [`burler-git-tag-list-mutating`](design-burler-git-tag-list-mutating.md), [`fork-audit-git-dir-probe`](design-fork-audit-git-dir-probe.md), [`dependency-await-board-lock`](design-dependency-await-board-lock.md)

Imported from [issue #453](https://github.com/Knatte18/loomyard/issues/453).

**What happened.** A circling decision marked a review finding in scope, and a ruling recorded half a minute later said to leave that part unbuilt.
The next review round cited only the first, so its `fix` asked for a build the later ruling rejects.
From the fixer's note: "The round-1 circling decision marks F3 in scope, and a ruling recorded half a minute later says to keep the origin read unbuilt."
"Finding the ruling took a search of the decision record, and the ruling's premise turned out to be false as well."

**Why it is abnormal.** The review and fix agents of a round should see the decisions and rulings in force.
A fixer that does not search the record would build what was rejected.

**What to do.** Give the review and fix rounds the later rulings that bear on a finding, or mark the earlier circling decision as narrowed when `lym loom decision rule` records one.
A ruling's premise was also not checked when it was recorded.

Provenance: cross-hub-depends-on/burler-code-r2.md
