# Count a git tag that names no tag as list-only in the Burler audit

Burler's audit of fork commands counted `git tag --sort=-v:refname` as git-mutating, although git runs it as a list.
A `git tag` call with no tag-writing option and no operand now passes, as a bare `git tag` and list-mode forms do.
Examples are `git tag --sort -v:refname` and `git tag --format='%(refname:short)'`.
An unparsed short-option cluster, such as `git tag -ln`, still counts as git-mutating.

Closes #452

In `gitTagListsOnly`, a word the shell may split at unexpanded text counts as a possible operand,
so `git tag --sort=$X` and `git tag --format $(pwd)` stay mutating, while `git tag -l $X` passes.

One case gets stricter: such a word ahead of the first list-mode option now keeps the command mutating,
as in `git tag --format $ZZ -l v9`.
If the shell drops `$ZZ`, `--format` takes `-l` as its value and `v9` becomes a tag to create.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
