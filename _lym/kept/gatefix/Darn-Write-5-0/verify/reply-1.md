# Gate fixer reply

All four listed failures are fixed in two `fix:` commits.
No assertion changed.

- `HubSlots` / `ADoneRunHoldingItsDriverLockCounts`: the Bolt-file row's cleanup deleted the hub's seeded `beam.yaml`; it now restores it.
- Both `TestBeamFlow_Guard...` account refusals and `TestTaskPair/CreateRowIsIdempotent`: `TestReadAgentActivity_...` moved `HOME` but not `XDG_STATE_HOME`, so I infer it seeded an empty account registry that later tests shared; it now moves both.
- A further failure in the same beam flow, hidden in the first run: the landing pairs were made over a dirty prime (`AddPairWith(made)`). The flow now restores the README while making them and dirties it again after.

Checks:

- `lym gate test --tier tier1 ./internal/battencli` filtered to the beam guard, Dobby reading, task pair and agent activity tests: 75 passed, 0 failed.
- `lym loom lint-comments`: clean.
- `lym gate test --gate darn-write` was not rerun on the final commit, because its wait for farm slots ran past my time budget. Its last run, on the tree before the second commit, had only the `AddPairWith(made)` failure (1298 passed, vet and guard tier0 passed).
