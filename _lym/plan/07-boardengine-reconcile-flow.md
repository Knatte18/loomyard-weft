# Card 7 — boardengine-reconcile-flow

**Create:**
- `plan:internal/boardengine_test#TestOriginReconcileFlow` -> `func TestOriginReconcileFlow(t *testing.T)`

**Delete:**
- `internal/boardengine_test#TestEndedSetOnOrigin`
- `internal/boardengine_test#TestReconcileOrigin_EndedRuns`
- `internal/boardengine_test#TestReconcileOrigin_OwnedElsewhere`

**Uses:**
- `internal/boardengine/broadrig_test.go`

**Intent:** D5's origin-reconcile flow over the ended-set and reconcile tests, in package `boardengine_test`, tier1.

`TestOriginReconcileFlow` copies its hubs through `hubforge.CopyRegistered` with `reconcileTaskHub` and `reconcileTaskFinishedHub` of `hubtemplates_integration_test.go`, and adds and publishes its further pairs through `hubforge.AddPairWith` and `internal/gitkit` in the flow itself, never through a fixture type of its own (D4).
Its rows hold every outcome the three deleted tests assert: a pull where a local commit re-adds a run origin pruned; reconcile of each ended-run kind;
and reconcile of an entry owned elsewhere, kept or refused as the deleted cases assert.
A case that guards lost board entries keeps a row of its own (D6).
Rows run as parallel subtests; none sets an environment variable.

The registrations of `hubtemplates_integration_test.go` call `publishReconcilePairs` (`:22`, `:32`), which calls `addPublishedPair` (`originreconcile_integration_test.go:64`), and `addPublishedPair` calls `publishBoard`.
Those three helpers therefore stay: they move, unchanged, from `originreconcile_integration_test.go` into `hubtemplates_integration_test.go` beside the registrations that build with them, both files being package `boardengine_test`.

Deleted: `TestEndedSetOnOrigin`, `TestReconcileOrigin_EndedRuns` and `TestReconcileOrigin_OwnedElsewhere`, with the helpers only they used, `newReconcileHub` among them;
a test file the deletions empty is removed.
`hubtemplates_integration_test.go` stays, since the flows copy its registrations.
Record each deleted test and subtest under the reconcile family in `.scratch/test-cut-figures.md`'s rule map, and write those rule-map lines into this card's commit message body.

**ImpactSummary:** Test-only: one tier1 flow replaces three reconcile integration tests, and three publishing helpers move beside the registrations that call them; no production code changes.
