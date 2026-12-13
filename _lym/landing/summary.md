# Burler fixer: commit by own paths and run the guard tests

A source-scope burler fixer commits once per finding, or once per group of findings that share a file,
but its fix-scope rules said only to commit once green.
That caused two defects.

- **A commit swept in another finding's staged files.**
  A file removed with `git rm` for one finding stayed staged,
  and the next finding's `git add <paths> && git commit` committed it too.
  That commit mixed two findings and did not build alone, and the fixer cannot amend it.
- **Green missed the repository-wide guards.**
  The fixer tested only the packages it changed,
  so a guard test outside them, such as the file-length guard in `cmd/lym`, never ran, and a broken tree passed.

`fixScopeRules` in `internal/burlerengine/prompt.go` now tells a source-scope fixer:

- Green means a `lym gate test --guards` call passes.
  It names as targets the Go packages the fix changed,
  or no target when the fix changed no Go package or the hub's scoper is not `go`.
  Under a scoper that refuses `--guards`, the fixer runs the call without it.
- Each commit takes only the paths its findings changed.
  A new file is staged with `git add -- <path>`,
  and the commit is `git commit -m <message> -- <paths>`, naming every changed path, a removed one included.
  A bare `git commit`, `git commit -a` and `git add -A` are ruled out.

The package doc's FixScope section states both rules.

Closes #448
Closes #447

## Design decisions

- The guard tests are reached through the existing `--guards` flag rather than a hard-coded package such as `cmd/lym`.
  The flag finds tests marked `//lym:guard`, so a marked test added in another package is covered too.
- `lym gate test` itself is unchanged, since changing what it runs by default would affect every other caller.
- A pathspec commit was chosen over a `git diff --cached --stat` check before each commit.
  It leaves unrelated staged entries out mechanically, while a check would need the fixer to act on what it read.
- The overlay-scope rules are unchanged: that fixer runs no git.

## To check by hand

- For a fix that changed no Go package, or under a scoper other than `go`,
  the green rule in `fixScopeRules` in `internal/burlerengine/prompt.go` names no target.
  Check that the call this yields covers such a fix, in particular under the `python`, `dotnet` and `typescript` scopers.

## Merge danger

**Door:** two-way
**Blast radius:** burler
