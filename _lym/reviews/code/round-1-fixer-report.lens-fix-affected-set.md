```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the fixer's change set against each set-premise finding's sites.

Left unchecked: none. F1, F2, F4, F5, F9, F10 and F11 were checked with two shared searches, F3 with its own trigger search, and F8 from context. F6 and F7 have no set premise.

Findings:

- **LOW**: the `violationWayForward` doc comment, `internal/burlerengine/cluster.go:941` (F4/F5 set).
  - The comment was left as "so the operator is never sent to revert what no fork wrote".
  - The way forward it describes no longer says "revert what the fork wrote". It now says to inspect the working tree, HEAD, branches, tags and remotes "for what the fork changed, undo it".
  - The comment also keeps the "no fork wrote" framing that F5 removed from both messages, since the audit cannot see Bash writes.

Otherwise the sets are covered:

- **Push-redirect triggers (F3):** both briefs name `ln`, the config keys, and a remote change under `--git-dir`/`--work-tree` or after a bare `cd`/`cd -`. These match the sites that clear `dirKnown` (`cluster.go:224`, `:609`) and call `redirectPushes`.
- **Way-forward strings (F4, F5):** the assertions in `cluster_test.go` and `fix_test.go` are the only ones on the old text, and both are updated.
- **Fork rule statements (F1, F2):** the two audited briefs are updated. The assist brief keeps the full ban and no fork audit covers it.
- **Stale docs and test comments (F9, F10, F11):** the searches found no other stale site.

Tool calls:
1. `git grep` for read-only statements: the context's search did not cover that wording.
2. `git grep` for stale audit claims: needed to find members the review did not name, after the edits.
3. `git grep` for redirect and `dirKnown` sites: a fresh line list of the F3 trigger set after the edits.
