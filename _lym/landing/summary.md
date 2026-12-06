# Fast fabriccli tests: verb decisions at tier0, fewer hubs at tier1

`internal/fabriccli`'s tier1 run (the tests that build a real hub, selected by `tiergate.Require(t, 1)`) took 35 to 55 s, most of it in scenarios that built a hub, a pair or a clone per step,
and in a worktree-seam test that runs alone before every parallel test starts.
This change moves the command layer's own decisions into code that needs no git, tests them as tier0 table rows,
and cuts the tier1 scenarios to the steps only a real hub shows, sharing one hub, pair or clone across them.

## Production

- `runReconcile` now builds its envelope and its failure through `reconcileReport`,
  over the pair walk and a `hubConfigHeal` value holding what the hub-wide heal came to:
  its results, a commit failure, a skip detail or a push failure.
  The behaviour is unchanged: a failed pair still takes precedence over a failed heal, and the fields are the same on both paths.
- The merge verbs print through `writeMergeEnvelope`, which returns the exit code instead of setting it on the command,
  and merge-in asks `mergeInChecksInFlight` whether to read the implementer's state.
  `setMergeExit` is gone.
- `docs/research` records on the test-time study and its index that `internal/fabriccli`'s tier1 scenarios were cut.

## Tests

New tier0 tests (no git, no hub) in `verbdecisions_test.go`:

- `TestReconcileReport`: a heal from the prime, a board started from the template and its warning,
  a skipped heal, a rejected board commit, a rejected board push, and a failed pair over a failed heal.
  These replace the reconcile rows that broke a hub's board with git hooks or an unreachable remote.
- `TestWriteMergeEnvelope`: the conflict, refused-conclusion, hard-failure, moved and up-to-date envelopes,
  with which of them check for a run in flight.
- `TestWebsterInFlightWarnings`: merge-in's warning over real Webster and Weaver state files in a temp directory,
  including the `arras.implementer` fallback beside a corrupt Webster state.
  These replace merge-in calls over a real hub.
- `TestCloneDestination`: the hub directory with no `--into`, an absolute one and a relative one,
  replacing a second full clone.

Tier1 changes:

- `TestCommand_CloneAndReconcileOverAClonedHub` keeps one clone and one reconcile over its hub.
  That reconcile also checks a board key the template lacks is kept, which was a reconcile of its own,
  and the clone checks a healthy clone's empty `seam_warning`.
  It keeps two reconcile failures the tier0 rows cannot show end to end:
  a rejected board push fails the verb with a non-zero exit and the envelope kept,
  and a skipped heal names the failed fetch in `hub_config_detail` before a strict config load fails.
- `TestCommand_HubMutationScenario` pushes and unwires one task pair instead of adding and removing two.
  It drops its reconcile steps, which the tier0 rows and `internal/configsync`'s seeding tests cover.
  Merge-in's in-flight warning reaching the envelope is pinned in the merge scenario.
- `TestCommand_AdoptRemoteWeftScenario` switches one checkout pair through every checkout step instead of adding four.
- `TestCommand_MergeScenario` runs one two-path conflict flow.
  It covers merge-in, status, a refused conclusion, merge-stage with a duplicate and with a non-conflicted path,
  and the conclusion with `-m`.
  Abort, up-to-date, squash and self-abort keep a step each, and squash and self-abort share one target pair.
- The hub pull tests share one hub and one second clone,
  through a released wait, a dirty prime and a cancelled wait.
- The weft-sibling refusal moves into `TestCommand_Anchor`'s moved pair, so no test builds a `backend` hub template.
- `TestWorktreeSeam_CloneAndPullVerbs` drops its engine-level pull, one `CloneAndWire` and its healthy clone.
  It checks the seam's log warning on the verb's own pull, and the made-before-walk order on the failing clone.

## Times

Each run is the package's tests at one tier with `-count=1 -v` on one machine, one at a time.
The package time is the `ok` line. The machine was shared with other runs, so the load varied between runs.
The after runs were taken at `e5c18ad09`, before three tier1 assertions were added to the clone and merge scenarios
(the skipped-heal detail, the rejected-push exit and merge-in's warning in the envelope);
no run was repeated on the final commit.

| Side | Commit | Tier | Package time | Wall | Load (1 min) at start |
|---|---|---|---|---|---|
| Before | `86523fd83` | tier1 | 54.8 s | 62.7 s | not read |
| Before | `86523fd83` | tier1 | 35.4 s | 36.3 s | 38.9 |
| Before | `86523fd83` | tier0 | 0.11 s | 5.9 s | 32.6 |
| Before | `86523fd83` | tier0 | 0.06 s | 0.9 s | 35.8 |
| After | `e5c18ad09` | tier1 | 9.9 s | 10.9 s | 14.6 |
| After | `e5c18ad09` | tier1 | 27.4 s | 28.1 s | 12.9 |
| After | `e5c18ad09` | tier0 | 0.09 s | 1.0 s | 15.6 |
| After | `e5c18ad09` | tier0 | 0.07 s | 0.8 s | 15.6 |

The 15 s tier1 target is met by one after run and missed by the other, and the load differs between the two.

## Design decisions

- **Behaviour the engine does not test end to end stays at tier1.**
  Adopting a records branch from origin by checkout, reconcile and add, the refusals when origin is unreachable,
  the rollback of a failed adopt, the dormant fork without an origin remote, the leftover-branch refusal,
  the prime push's skipped code branch, and the seam warning on clone and pull
  have only `internal/fabriccore` rule rows or no test below this package.
  So those steps were kept, on fewer hubs and pairs, rather than dropped.
- **The cancelled hub pull runs last.**
  A cancelled wait may leave its ticket in the parent lock store, so no pull follows it,
  and the lock store is asserted empty only after the other two steps.
- **The dirty-prime pull goes through the verb, the held-lock pulls through the run function.**
  That keeps the `pull --hub` dispatch covered while the held steps can cancel their context.
- **The serial tests stay serial.**
  The remove scenario sets `FABRIC_SKIP_PUSH` and installs the board replay for the process,
  so it still runs before the parallel tests; splitting it was left out.

## To check by hand

- Run the package's tier1 tests twice on the final commit with `-count=1 -v`, with no other load on the machine,
  and compare the package time with the table above.
- `internal/fabriccli/cli_test.go`, the clone test's reconcile steps: the rejected-push exit and the skipped-heal detail
  are not in the timings above.
- `internal/fabriccli/mergescenario_integration_test.go`: the merge-in in-flight warning reaching the envelope
  is not in the timings above either.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccli
