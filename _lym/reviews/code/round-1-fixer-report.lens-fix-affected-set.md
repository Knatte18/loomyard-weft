```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the fix's change set.

Findings left unchecked: none of the set-premised ones (F1, F2, F3, F5, F6, F7, F8, F9).

no findings

- The `Agents` seam and `readAgentActivity` have no caller left on the old signature, including build-tagged tests.
- No stale "busy means work" or "state is only logged" text turned up in `internal/dobbyengine` or `internal/battencli`.

Tool calls:
1. Grep for busy and "only logged" wording and for overrun text in docs: my context lacked a tree-wide search for F2, F6 and F7.
2. Grep for live-wait and overrun sites: my context lacked the post-edit list of sites for F3 and F9.
3. Grep for callers of the changed signatures across `internal`, `cmd` and `tools`: `go vet` had covered only three packages, without build tags.
