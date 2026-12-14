```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each finding's search and check that the fix to cards 4, 7 and 8 covers every member.

**Unchecked findings:** none (F16, F17 and F18 were all rerun).

**BLOCKING: `Alias` has the same gap F18 fixed for `IsCommit`**
- **Changed text:** card 7 `Lookups` (`IsCommit(at RepoAt, rev)`, with `Alias(dir, name)` left as it was), and card 8 `realLookups` (only `Repo` and `IsCommit` take the call's options).
- **Problem:** `git --git-dir=&lt;code store&gt; ci -m x`, run outside every repository with `alias.ci = commit` in the store's config, reads the alias without `--git-dir`. It finds nothing and takes the card's "not found passes" path. The real git then expands the alias and commits, moving the branch with no refusal.
- **Evidence:**
  - Card 7 declares `Alias(dir, name)`, and its reading rule says "not found passes, as `git lfs` and other external commands do".
  - Card 8 reads it as `config --get alias.&lt;name&gt;`, with only `GIT_DIR` and `GIT_WORK_TREE` carried over, not the `--git-dir` and `--work-tree` options.
  - That real git expands the alias from the named repository's config is from my knowledge of git; I did not run it.
- **Change:** make it `Alias(at RepoAt, name)`, have card 8 hand on the same options, and add a `TestRead` row for it.
- **Related:** `-c alias.ci=commit ci -m x` also looks invisible to that lookup, since the card does not say `Alias` takes the call's `-c` values.

**F16 and F17:** no findings.
- **F16:** the `hostRunReason` uses in `hostgit.go` and `hostmerge.go` keep the same text. No test or other card pins the literal or still tells the implementer to edit `moveOwnRef`.
- **F17:** card 4 was the only card that read the own branch through `Open`.

No throwaway repository was created.

Tool calls (the context lacked each search result):
1. grep of the plan cards for reset-form and `IsCommit` text: failed on regex complexity, read nothing.
2. grep of code and cards for reflog-mark sites: failed the same way.
3. grep of the plan cards for own-branch reads: failed the same way.
4. grep of the plan cards for `IsCommit` and reset forms: cards 5, 7 and 8 had not all been searched for these.
5. grep of `internal`, `cmd`, `pattern` and the cards for the reflog mark: the earlier search did not cover `pattern` or every card for all four names.
6. grep of all cards for `PairOwnBranch`, `Open` and config loading: the earlier search did not cover these names in the cards.
