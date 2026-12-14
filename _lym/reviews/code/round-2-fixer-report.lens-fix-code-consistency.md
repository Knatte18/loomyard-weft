```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change set agrees with its surroundings and covers every text that said each run's note waits.

Sets left unchecked: none. F1 is the only finding, and I reran its search for wait wording outside the two `beamcli` files already in context. `triageNotes` and `filingRunsInFlight` have no other callers.

Findings:

- **LOW**: the `beam.triage_batch_min` cap flag text still says every filing run is waited for.
  - `internal/dobbyengine/reinterpret.go:189`: `triageBatchCapMeaning` reads "which now caps a note's total wait, the wait for the run that filed it included". The operator sees this line.
  - `internal/dobbyengine/reinterpret.go:204` has the same claim in a doc comment: "it now also bounds the note's wait for its run".
  - After the fix, only a `driver` run's note (and an intake agent's) waits. Both texts need "the driver run that filed it" or similar.
  - F1's `fix` did not name these sites, and the change set left them unchanged.

Extra tool calls:

1. Broad `git grep` for wait wording: failed on pathspec syntax. My context only had searches over a fixed file list.
2. Same search with corrected pathspecs: the output was too large and was persisted unread.
3. Narrower `git grep` over the engine, setting, board, beam, docs and contracts paths: needed to find wording in files my context had not searched, including the two `reinterpret.go` sites.

No throwaway repositories were created.
