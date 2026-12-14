# Card 1 — runproc gains the view-action role and a record removal

**Create:**
- `plan:internal/runproc#RoleViewAction` -> `const RoleViewAction = "view-action"`
- `plan:internal/runproc#Remove` -> `func Remove(dir, owner string, rec Record) error`

**Edit:**
- `internal/runproc#TestRegisterAndList`

**Extends:**
- `internal/runproc/doc.go`

**Intent:**
`internal/runproc` gains the role a hub view action's child registers under, and the one export that removes a record.

- `RoleViewAction` joins the role constants in `record.go`: a `lym` verb the hub view runs as the operator's child, registered under the owner of the run it acts on, or `HubOwner` for a verb in the prime.
  It is not added to `subjectPassSpared` or `runPassSpared`, so a run's `EndSubject` and the hub's teardown end it with the run's or the hub's other processes, as D9 asks.
- `Remove(dir, owner, rec)` deletes the record file `recordPath(dir, owner, rec)` names and its `.lock` file, the pair `lister.list` deletes when it prunes.
  A file already gone is no error, since `List` may have pruned it first.
  It is for the process that waited on a registered child and saw it end; it signals nothing.
- `doc.go` says that `RoleViewAction` exists and whose processes it marks, and that the waiter of a child may remove the child's record through `Remove` once the child ended, while no process removes its own record.
  The `PATTERN-child-processes` rule "Nothing removes its own record" stays true and needs no change.

Test: `TestRegisterAndList` (tier0) gains one step: a registered record under an owner, removed with `Remove`, is gone from `List` and its two files are gone from the owner's directory; a second `Remove` of it returns nil.
The step adds well under 0.1 seconds to one tier0 run.

**ImpactSummary:** Two additions to runproc with no caller yet; no existing role set, sequence or caller changes.

**Commit:** 1: runproc: add the view-action role and a record removal
