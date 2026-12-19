# Pass a bug fix whose diff changes only prose through red-first

A `bug` fix that changes only prose, such as a stencil or a doc, has no code a red-first test could reach.
Until now the red-first gate held such a fix until the run's parent recorded a `No test seam` decision,
so the run waited for as long as the parent was busy or away.

The red-first gate in `internal/loomshed/redfirstgate.go` now reads the task branch's merge base
and lists the paths the committed diff from it to HEAD changes.
When every path is a `.md` file, the gate passes with no decision and runs no check.
`gateslot.ProseOnly` judges the paths, so code decides and no agent does.
A diff that changes any other file still needs a red-first test or the parent's `No test seam` record, as before.
An empty diff is not prose-only.

`NewRedFirstGate` takes the merge-base reader as a new parameter.
`shedrecipe` hands it the reader the verify gate already gets, `Env.VerifyMergeBase`.
A nil reader, as a standalone run has, skips the prose-only pass.

The darn bug-entry fragment and the Discussion spec now state the pass, so the writer of a prose-only fix asks its parent nothing.
The package docs of `loomshed` and `shedrecipe` and `docs/overview.md` state it too.

## Design decisions

- The gate diffs the merge base against HEAD's commit, not the working tree,
  so an uncommitted revert of a code change cannot make a diff look prose-only.
- Prose is `.md` alone, one named constant in `internal/gateslot/redfirst.go`.
  Other text files, such as YAML config or templates, can carry behaviour, so they still need a test.
- The test is two rows in the existing table test of the red-first gate:
  a prose-only diff passes without running the check,
  and a diff that adds a `.go` file beside a `.md` file still runs the check and holds.

## Merge danger

**Door:** two-way
**Blast radius:** loomshed
