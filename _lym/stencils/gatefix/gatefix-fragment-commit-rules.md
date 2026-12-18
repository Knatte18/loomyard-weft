<!-- This is what every gate fixer that commits its fixes does: the commit's subject and trailer,
     committing before a wider check, the failures such a check shows that are not its own, and a clean worktree.
     The job body of each such fixer includes it after its own rules, with no pipeline.
     It declares no marker and no engine block.
lym-stencil: sha256=cc704d4ca544578aeef8551fb0c37dfc7d24a8b8714bbd8af4a54aaef8b063e0 build=10a80ec9a514253254384bea069ef9e224b71a1b time=2026-12-18T17:40:13Z -->

{{template "gatefix-fragment-commit-subject"}}
- Commit each fix before you run a wider check: the gate judges only the committed tree, and a fix left uncommitted when your time runs out is lost to it.
- A failure a wider check reports that the report does not list, and that your own edits did not cause, is not yours to fix:
  name it in your reply, with its test or file, and do not chase it: fix the listed failures and any your edits caused, then write your reply.
- Leave the worktree clean: no uncommitted change may remain when you end your work.
