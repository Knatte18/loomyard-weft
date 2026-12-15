Fixed `TestOverview_RealFilePassesCheck`: the `PATTERN-strand-broker` entry in `PATTERN.md` had 284 characters of rule text against the 280 cap.
I reworded it, keeping every clause, and committed it as `fix: shorten strand-broker pattern entry under the rule text cap`.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both exit 0 with no failures.
Nothing was left unfixed, and the worktree is clean.
