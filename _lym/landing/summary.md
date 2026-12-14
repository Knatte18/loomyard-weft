# Count a git tag that names no tag as a list in the fork audit

The cluster review's fork audit counted `git tag --sort=-v:refname` as git-mutating and halted the review, though git runs it as a list:
`git tag` lists tags whenever no operand names a tag, whatever list-output options it carries.

`gitTagListsOnly` in `internal/burlerengine/cluster.go` passed a `git tag` only when it had no words at all or carried a list-mode option such as `-l`.
It now also passes one with no tag-writing option and no operand.
A word after a bare `--` is an operand, so `git tag -- v1` still counts as creating a tag.
A tag-writing option such as `-d`, `-a` or `-m`, and any unparsed short-option cluster, still keep the command mutating.

The package doc states the widened rule, and `TestFirstMutatingGitCommand` gains rows for `--sort` in both value forms and `--format` with no operand,
and for a tag name beside `--sort` or after `--`, which stay mutating.

## Design decisions

- An option the audit does not know, given with a separate value, makes that value look like an operand, so the command stays mutating.
  That errs toward a halt rather than a missed tag write.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
