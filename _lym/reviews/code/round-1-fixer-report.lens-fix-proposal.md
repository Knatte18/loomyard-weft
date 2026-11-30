```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals that the fixer carried out as proposed (F2–F10; F1 is not fixed as proposed).

no findings

What I tried to break:
- **F2:** `runRule` runs nothing but an empty reread between a dirty replay and the `FieldWeftDirty` read. `weftDirtyPaths` ran under these locks at the base too, and the release after `runRule` covers any other exit.
- **F3:** only `judgeRetry` compares against `OutcomeFailed`. A first push that ends in a refusal still classes as `other`, and `errOf` returns the retry's own error.
- **F6:** `FieldWarpFetch` is asked once. The snapshot already holds the side facts at that point, so `WeftWarned` matches the end verdict.
- **F7:** with the top-level `t.Parallel` dropped, the capturing subtest does not overlap its parallel sibling.
- **F4, F5, F8, F9, F10:** I could build no case where the proposal is wrong.

I made no tool calls; the inherited context held everything the lens needed.
