# Fixing the closed-area removal, code round 1

Files removed with `git rm` for one finding stayed staged, and the next finding's `git add <paths> && git commit` swept them into its commit.
The commit does not build alone and cannot be rewritten here.
The per-finding commit rule would have held with a `git diff --cached --stat` check before each commit, or with `rm` in place of `git rm`.
