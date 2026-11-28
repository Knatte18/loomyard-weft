```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fix change set.

Findings left unchecked: none of the set-premised ones (F1, F2, F7, F8, F11 searched; F6 and F12 judged from the call-site search and the tests in context).

**LOW**: F8's rewording, test comments left as they were. The single "active batchifier" wording the fix removed from production comments still stands in their test twins:
- `internal/websterengine/partition_test.go:92`: "With no state, the active batchifier's grouping applies."
- `internal/websterengine/partition_test.go:94`: "whatever batchifier is active"
- `internal/websterengine/partition_test.go:118`: row name "no state returns the active batchifier's grouping"
- `internal/websterengine/partition_test.go:137`: row name "…while a grouping batchifier is active"
- `internal/websterengine/rebaseline_test.go:149`: "re-batched by the active batchifier"
- `internal/websterengine/runlevel_test.go:1345`: failure message "the active batchifier's partition"
- `internal/websterengine/runlevel_test.go:1684`: "formed once by the active batchifier"

The other sets are covered:
- **F1:** the only remaining `KeyName("webster", …)` literal is `internal/webstercli/keynames.go:9`. It is for another key and the fix did not touch it.
- **F2:** every production `batcher.Named` call site has a way forward (loom wire, the Preflight closure, both webstercli prologues, the loomshed rows).
- **F7:** both webstercli sites go through the changed `configLoadError` branch.
- **F11:** no expected reason is still built from `batchifierWayForward`.

Tool calls:
1. Grep for single-active batcher wording across the repo: the context held only the earlier, narrower, test-excluding search.
2. Grep for `batcher.Named`, `LoadProfiles`, `ProfileWeights` and `resolveBatchifier` call sites: the context had no repo-wide call-site list.
3. Grep for literal webster/weaver key names and `batchifierWayForward` uses in tests: not searched before.
4. Grep for batcher.yaml refusal text and flag help in tests and goldens: the context lacked a repo-wide view of dependents on the changed wording.
