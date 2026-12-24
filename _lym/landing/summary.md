# Rewrite comments in lymnet, cmd, tools and many internal packages

Rewrites the comments and docstrings of the Go code to the repository's writing rules,
mostly shortening them and breaking long lines at clause boundaries.
It covers these paths, one part of a rewrite of the whole repository:

- many of the `internal` packages in the second half of the alphabet, but not all of them
- `lymnet`, `cmd` and `tools`
- the Go files of `contracts`; its stencils, specs and recipes are unchanged

`testdata` directories are left out.

No code changes.
Some trailing comments on struct fields, variables and statements are removed or moved above their line,
and `gofmt` realigns the lines around them.

## What to expect from the new comments

The rewrite was not reviewed for accuracy.
Some facts the old comments held are dropped, and small errors in the new ones are accepted.
Comments noticed to contradict the code are left as they are, to keep this change to wording;
do not read a rewritten comment as checked against the code.

## Merge danger

**Door:** two-way
**Blast radius:** comments
