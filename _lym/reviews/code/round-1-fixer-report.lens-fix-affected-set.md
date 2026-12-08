```yaml
lens: fix-affected-set
outcome: reported
```

Task: re-run the searches behind each set-based finding and check the fix covers every member.

Findings left unchecked: none. I re-ran the searches for F3, F4, F6, F7 and F8. F1, F2 and F5 are about sites and one guard, not sets; each fixed site is in my context.

No findings.

- **F3 (orch text saying the verbs refuse it under a hold):** a search of `contracts/` and the stencils for wording about the hold refusal, the deadline wait and the arbiter hold finds only the two rewritten lines, `role-run-calls.md:56-57` and `role-chases.md:11-12`. Every other stencil hit (`loom-template-arbiter.md`, `shed-template-driver*.md`, `autonomy-kind-gate-hold.md`) is about other holds.
- **F4 (hand-on cause lists that read `overridden` as a fault):** the only list of fault causes in prose is at `role-run-calls.md:105`. It stays without `overridden`, and the new lines 108-109 say that cause is no fault.
- **F6 and F7 (one-settler wording, and parent-identity claims):** across `contracts`, `internal` and `docs/specs`, outside the files already changed, the remaining "settler" hits are only the `Settler*`/`SettleRecord` identifiers in `internal/sheddriver`. They are a different concept. "any other caller" at `agentshuttle.go:28` is about API-error retries. Within the changed files, all five F7 sites are reworded: the `circling.go` header, the `settlerRefusal` doc, the `circlingVerb` doc, the `Long` help, and `loomcli/doc.go`.
- **F8 (blast radius):** the summary now reads `**Blast radius:** arbiter`. `lym loom validate-description` passed. The `settleExisting` change is in `shedarbiter`, so the batten driver's arbiter is covered too.

Calls made:
1. Grep of non-`_lym` sources for the old hold-refusal and one-settler phrases: the review named only some sites.
2. Grep for hand-on cause lists, and for circling-verb wording near "arbiter" or "refuse" in the contracts: needed the full F4 and F3 sets.
3. Grep of every arbiter-mentioning contract and stencil for hold or deadline wording: to find F3 sites beyond the two the review named.
4. Grep for "settler", "another caller", "verbs admit" and "overridden" across `contracts`, `internal` and `docs/specs`: the remaining F6 and F7 sites.

No throwaway repositories created.
