```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. I traced the round's changed functions with concrete inputs, checked their callers, and checked that the tests fail with the defect in place.

No findings.

- **`commitSandboxConfig` (F1):** with an empty board dir, `Set` fails inside the write and the error comes back wrapped. With a present board dir, the commit holds `_lym/config/loom.yaml`, relative to the Bolt repo, and the red-checked integration test covers it.
- **`LoadConfig` (F2):** every origin is now checked. Template, machine and local layers were already checked, so only the Bolt layer's behaviour changes. A legacy account number still passes, through `AccountFormLegacyNumber`. Both changed rows went red with the skip restored.
- **`foldPrimeConfig` and `foldPrimeFile` (F3):** an absent or empty board file parses to a nil root with no error (`parseMappingRoot`, layers.go:691), so the new board check never refuses a missing file. A non-mapping root is refused, which matches `Merge`. An unparseable prime file is held, and the walk then fails at the prime's own step with the new prime way forward. The row checks that ending and went red with the parse check removed.
- **`renamePrimeBeamValues` (F4):** a held file is written back to its bytes from before the rename, so it stays committed. The prime's worktree step in the same walk then commits the partial rename, and a later walk folds it. The three-walk test went red with the held branch disabled.
- **`configAwaitsWalk` (F5):** a worktree reconcile never creates an absent worktree file (configsync.go:383-384). So a walk does not leave the prime's anchor holding a file that would make every later verb walk again. The added assertions went red with the prime check disabled.
- **`walkHub` and `WorktreeError.Error` (F7):** an error without a file still hits the `File == ""` case first, and a template base still hits the `Module == ""` case first. Only a prime file error with a module takes the new message.
- **`commitPrimeFold` (F10):** a commit that landed with an error returns nil, and one that did not land unstages its files and returns the error, as before.

Calls beyond my context:
1. A grep of `configsync.ReconcileAll`, and `yamlengine.parseMappingRoot`'s text, to see whether the prime's step creates worktree files and how empty YAML parses. Neither was in my context.
2. A grep of `reconcileSparseFile`'s handling of an absent file, to confirm the reconcile writes no absent worktree file. My context did not hold it.

I created no throwaway repositories.
