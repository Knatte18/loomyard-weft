# Build the lym command that files a ready sampler task for a repo rewrite

`repo-rewrite` · Task · sketch, loom, shuttle, docs · starting · Worktree-Create

Decision record: [Sketch](decision-repo-rewrite.md)

## Wanted (operator, 2026-12-23)

A repository's docstrings, comments and doc files must be rewritten as a whole when its writing rules change.
The operator does this in several repositories that all run lym, so it is a built-in function of lym, not a script of one repository.
This entry builds the tool and rewrites nothing.
Running a rewrite with it is a separate `sampler` task, another time.

Operator decisions (2026-12-23):

1. A lym command puts a finished draft task on the board, with ready instructions for the whole rewrite.
2. The task is interactive, a `sampler` run.
   Its session works out with the operator what the rewrite covers and focuses on, and runs a pilot with the operator,
   before it starts any lead.
3. The pilot runs first and shows the quality and correctness of the result.
4. No Code-Review of the diff: far too much changes.
   Spot checks take its place.
5. In the interactive part the operator chooses the model and the effort of each kind of work, and can say it broadly:
   "sonnet on everything", or up to Opus on large doc files.
6. The defaults are Haiku 5.5 at medium effort for existing, short docstrings,
   and Sonnet at medium effort for the larger docstrings and for doc files.
7. Every agent loads the relevant scribe skills, coordinator and leads included.
8. The tool is for text only, never for code.
   With that, the pilot's comparison of models, the finer ownership rules of `settle` and the two new lint findings are out too.

The design is the decision record stored with this entry.

## The shape that worked before

The last rewrite of every comment in loomyard is `comment-cleanup`, landing `f7465bd86`,
Bolt tag `refs/tags/archive/comment-cleanup/dd143ece7387`:

- One coordinator on Opus, about six sessions on Sonnet under it, and up to 20 workers under each.
- Two workers must never edit one file at once, which happened there.
- The first 502 workers loaded no skill, and every file had to be covered again.
- Haiku ran at xhigh effort, where medium is enough.
- The three pilot workers on Haiku peaked at 218,860, 219,497 and 269,342 tokens, against an aim of about 75,000.

## Not in this task

- Rewriting code or tests.
- Rewriting any repository's text.
- Any change to scribe.
