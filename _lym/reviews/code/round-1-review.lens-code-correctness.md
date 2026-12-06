```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with a concrete input, including the failure of each call it makes.

**Per function or branch: the case I ran, and whether it is correct**

- **`runReconcile`, heal construction (`fabric.go`)**
  - `commitErr != nil` with nil `results`: still returns early through `errWithRecord`, as before. Correct.
  - `commitErr != nil` with results present: `heal.commitErr` is set and nothing is pushed. `outcome` returns the error text and a `hubConfigFailure`, the same as the old `case commitErr != nil`. Correct.
  - `commitErr == nil` with `healed.Skipped` set: only `skipDetail` is set and there is no push. Correct.
  - Boundary, `Skipped` set with an empty `SkipDetail`: the old code had no push and no detail. The new code has an empty detail and a nil `pushErr`, so `outcome` gives ("", nil). Same as before. Correct.
  - `commitErr == nil` and not skipped: the push runs. A failed push gives `pushErr`, then the "committed but push failed" detail and a failure. A successful push gives no detail. Correct.
  - Push order: the push still runs before `LoadConfig` and `top.Reconcile`, as before. Correct.
- **`runReconcile`, `healFields` on a failed `LoadConfig` or `Reconcile`:** `heal.outcome(boltDir)` returns the same detail the old `hubConfigDetail` held, for each of the three causes. Correct.
- **`hubConfigHeal.outcome`, called twice:** it is pure. `hubConfigFailure` and `HasUnclassifiedFailure` change no state, so the two calls agree. With every field zero it returns ("", nil). Correct.
- **`reconcileReport`**
  - Nil `results`: `hub_config` is an empty, non-nil slice, as before.
  - A template-seeded board adds the warning, as before.
  - A failed pair together with a failed push returns the pair error. The fields still carry `hub_config_detail`, which matches the old precedence and keeps the envelope.
  - Empty `Pairs`: `failedReconcilePairs` returns nil and the heal failure passes through. Correct.
- **`writeMergeEnvelope`**
  - `err` set with conflicts: `unresolved` fields, no warnings.
  - `err` set without conflicts: plain `errWithRecord`.
  - Conflicts without `err`: `errConflictsWithRecord` with warnings.
  - Otherwise the ok envelope, with `warnings` only when non-empty.
  - Every path returns exactly one exit code and writes exactly once. Correct.
- **`mergeInChecksInFlight`:** the expression is identical to the old inline condition. Up to date with no conflicts gives false, a hard failure gives false, and a moved or conflicted result gives true. Correct.
- **merge RunE, switch rewrite (`merge_verbs.go:232-243`):** each of `--continue`, `--abort` and default assigns `res, err`, then `SetExit(writeMergeEnvelope(...))` runs once. The pre-flight refusals return before the switch, so nothing prints twice and no path is skipped. Correct.
- **merge-in RunE:** `SetExit` gets the returned code, the same as `setMergeExit`. Correct.
- **`TestCommand_AdoptRemoteWeftScenario`, shared checkout pair**
  - `CheckoutRefusesUnreachableOrigin` expects the pair still on `archivedBranch`, which the previous step left it on.
  - `CheckoutForksWithoutOriginRemote` pushes the origin tip, and `git remote remove` drops the remote-tracking refs. A fork from the current weft HEAD therefore differs from `originTip`, while a wrong adoption would equal it. Correct.
- **`TestCommand_PullHub`**
  - The released step calls `release()` explicitly and again from the defer. This double release was already in the base test, so the diff adds no regression.
  - The dirty-prime step restores the prime through its defer. The cancelled step comes last and skips the lock-store check. Correct.
- **`TestCommand_MergeScenario`, two-path flow:** resolving `flow-a`, then the refused continue listing [a, b], then staging `flow-a` twice, then the refused stage of `flow-b` plus the bogus path, then [b] still unmerged, then the refused continue listing [b], then stage and continue with `-m`. Each state follows from the step before it. Correct.
- **`TestWebsterInFlightWarnings`, corrupt-state rows:** `websterengine.RunInFlight` checks only that the files exist and parses only `outcome.yaml`, so a corrupt `state.json` still reads as in flight. The fallback row's expected Webster warning holds. Correct.
- **`TestCloneDestination`:** `elsewhere/hubs/..` cleans to `elsewhere`, and a relative `--into` joins under `cwd`. Correct.

**Findings:** none. No wrong result, swallowed error or inconsistent failure-path state turned up on any traced path.

**Tool calls**
1. `adoptremote_integration_test.go:20-46` and `merge_verbs.go:190-245`: the `pushOriginOnlyWeftBranch` body and the merge RunE around the switch were not in my context.
2. `websterengine/inflight.go` `RunInFlight`: needed to know whether a corrupt `state.json` counts as in flight, and it was not in my context.

I created no throwaway repositories.
