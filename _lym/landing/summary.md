# Rewrite the overview and the comments of four packages

Rewrites `docs/overview.md`, and the Go comments of `internal/rewriteengine`, `internal/rewritecli`,
`internal/slackcli` and `internal/stopclass`, to the repository's writing rules, so they are shorter and more direct.
Only comments change in the Go files, tests included.

In `docs/overview.md`, the headings, link targets, code blocks and table rows are the same as before.
The prose is reworded and shortened, and some details are left out on purpose,
such as the description of what `reed.json` holds.

Not every fact had to be kept, and small errors are accepted.
The rewritten Go comments were not checked against the code,
and a comment that already contradicted the code is left as it was.

## Merge danger

**Door:** two-way
**Blast radius:** documentation
