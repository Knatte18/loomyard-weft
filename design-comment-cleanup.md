# Lint comments that describe other parts of the system, and cut the existing ones

`comment-cleanup` · Note · enhancement, lint, docs

Depends on: [`tenting-removal`](design-tenting-removal.md)

Agents write many comments that say how another package, tool or caller behaves.
They go stale when that other part changes, a later agent trusts them, and one change of behaviour forces comment edits across the repository.
From GitHub issue #536, and step 4 of the plan in #537.

Measured on `528af50ab`, Go files without tests:

- 149,628 comment lines against 464,093 code lines, about one to three.
- 559 comment blocks longer than 15 lines, 379 of them outside `doc.go`.
  The longest, `internal/dobbyengine/doc.go`, is 999 lines.

Examples, each stating what another part does:

- `internal/creelengine/doc.go:101`: "No orch starts under tenter, so the refusal of an inject into an orch names a post to it instead."
- `internal/gaterun/doc.go:58`: "With its namespaces layer, tenter ends every process in its PID namespace once the line ends."

Scribe holds the rule: a docstring on every function, type and file says WHAT it does and never HOW,
and names no other package, tool or caller.
Nothing in Loomyard enforces it: `lym loom lint-comments` checks wrapped breaks and line length only,
and `docs/code-comment-conventions.md` says no mechanical check of the cross-reference rule exists.

## What to do

1. Add a length check to `lint-comments`: a finding for a new or grown comment block over a fixed number of lines,
   `doc.go` included with a limit of its own.
2. Add a check that does not wait for `quarry`: a finding for a new comment line that names another package or tool of the repository.
3. Cut the existing comments to the rule, one package first.
   Let a program pick the comments over the limit or naming another package, and leave the rest alone.
   An earlier rewrite of every comment took thousands of agents; this must not become another.

Items 1 and 2 are a task of their own, and item 3 follows it.
Item 3 comes after the tenting code is gone, so nobody rewrites comments on code that is about to go.

## The operator decides

Whether item 3 covers every docstring in the repository or only the ones the checks pick.
Recommended: only the picked ones, one package first, and a wider pass only if that package shows a need for it.
