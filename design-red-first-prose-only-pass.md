# Red-first gate passes a bug fix whose diff changes only prose

`red-first-prose-only-pass` · Task · bug, loom, stencil · running · Code-Burler-Review

## What is wrong

A `bug` entry whose fix changes only prose, such as a stencil or a doc, has no test a red-first check can judge.
Today the writer must ask its parent to record a `No test seam` decision with `lym loom decision add`,
and the run holds at the red-first gate until the orch answers.
The relay's answerer may not record decisions, so every such question reaches the orch, and the run waits as long as the orch is busy or away.
`review-fix-login-file-rule` (stencil bullet only) held this way on 2026-12-18.

## Fix

The red-first gate in `internal/loomshed/redfirstgate.go` passes, with no decision, a bug fix whose diff from the merge base changes no code:
every changed path is prose, such as a `.md` file.
Lym code judges the paths; no agent does.
A diff that changes any code still needs a red-first test or the parent's `No test seam` record, as now.
The darn bug-entry fragment and the Discussion spec state the new pass, so a writer of a prose-only fix asks its parent nothing.

## Not in scope

No new tests beyond the gate's own case: the pass is a test row in the existing red-first gate test,
and no fix gains a bespoke test from this change.
