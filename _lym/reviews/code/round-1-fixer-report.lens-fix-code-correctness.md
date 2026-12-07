```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1–F7 change set.

no findings

- **The only executable change (F5, assertions removed from `TestRaddleTable`):** with `case RaddleModeParent` broken, the `FirstSessionParent` and `ReturnParent` rows still failed through the other-mode check, and no signature or caller changed.
- **F1 forward path:** `dispatch` asks the orch under the forward's mail id, and `relay` replies to the original ask with that answer, so the new `orch-role.md` sentence can be carried out. `writeForward` quotes `message.Body` whole, apart from a trailing autonomy stamp.
- **Other changes:** F3, F4, F6 and F7 are comment or prose only, and the tier-0 run over the affected packages and `./contracts/...` had no failures.

Further tool calls: none. Throwaway repositories: none.
