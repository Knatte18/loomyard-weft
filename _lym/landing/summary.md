# Burler fixer: commit by own paths and gate with the guard tests

A source-scope burler fixer commits once per finding, but its fix-scope rules said only to commit once green.
That caused two defects.

- **A commit swept in another finding's staged files.**
  A file removed with `git rm` for one finding stayed staged,
  and the next finding's `git add <paths> && git commit` committed it too.
  That commit mixed two findings and did not build alone, and the fixer cannot amend it.
- **Green missed the repository-wide guards.**
  The fixer gated only the packages it changed,
  so a guard test outside them, such as the file-length guard in `cmd/lym`, never ran, and a broken tree passed.

## Change

`fixScopeRules` in `internal/burlerengine/prompt.go` now tells a source-scope fixer:

- Green means a `lym gate test --guards` call over the packages the fix changed passes.
  `--guards` runs every `//lym:guard` test of the module outside those packages,
  and a call without `--gate` holds none of them back.
  Under a scoper that refuses `--guards`, the fixer runs the call without it.
- Each commit takes only the paths its findings changed:
  a new file is staged with `git add -- <path>`,
  and the commit is `git commit -m <message> -- <paths>`, naming every changed path, a removed one included.
  A bare `git commit`, `git commit -a` and `git add -A` are ruled out.
  A pathspec commit leaves every other staged entry, such as another finding's `git rm`, staged and out of the commit.

The package doc's FixScope section states both rules.
`TestComposePrompt_FixScope` asserts that the rendered source-scope rules carry the pathspec commit form and the `--guards` gate call.

## Design decisions

- The guard tests are reached through the existing `--guards` flag rather than a hard-coded package list such as `cmd/lym`:
  the flag scans the module for marked guard tests, so a guard added in another package is covered too.
  The gate itself is unchanged, since every other caller's scope would change with it.
- The pathspec commit was chosen over a `git diff --cached --stat` check before each commit.
  The pathspec excludes unrelated staged entries mechanically, and a check would need the fixer to act on what it read.
  In a throwaway repository, a pathspec commit of a new file left a staged `git rm` out,
  and a later pathspec commit of the removed path recorded the deletion.
- The overlay scope is unchanged: its fixer runs no git and edits no code packages.

## Merge danger

**Door:** two-way
**Blast radius:** burler
