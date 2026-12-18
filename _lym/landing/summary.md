# Name darn or a motif reason in the arras release refusal

Releasing a task on the arras recipe with no stored decision record is refused.
That refusal named a bare `"recipe":"motif"` upsert as its way forward.
On a `bug` or `enhancement` task with no `motif_reason`, the board refuses that same upsert, so the refusal sent the user into a second refusal.

For such a task, `checkArrasReleases` in `internal/boardengine/arrasrelease.go` now names two routes:
the `darn` recipe first, since that is what the entry-type rule gives a bug or enhancement,
and a motif upsert that also sets `motif_reason` for a task that has a stated reason to run motif.
A task that already carries a `motif_reason`, or carries neither label, keeps the plain motif upsert.
The package doc in `internal/boardengine/doc.go` states the new wording rule.

`TestArrasRelease` checks the routes named for each case.
It then follows the named motif upsert and asserts the task releases, which pins the hint to what the board accepts.

## Design decisions

- The refusal points at `lym board entry-types` for the rule rather than restating it.
- The check does not tell a run's agent session apart from the operator.
  Such a session cannot set `motif_reason`, and the motif-reason refusal it would hit names its own way forward.

## Merge danger

**Door:** two-way
**Blast radius:** board
