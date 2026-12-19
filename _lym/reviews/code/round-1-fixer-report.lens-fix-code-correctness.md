```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed, through the fix-code-correctness lens.

no findings

- **F3 assertion** (`originreconcile_integration_test.go`, Bolt replay case): `filepath.Base(board)` and `originHead` match what the reconcile records. The red run with both recorders removed (`runReplay` and `cherryPickOnto`) failed on this line, listing only `tag_created`. Removing `runReplay`'s append alone left the test passing, but the reconcile still recorded the mutation then, so that is not the defect passing unnoticed.
- **F5 assertion** (`statuspushed_integration_test.go`, done-mark rows): each row has its own `delays` slice, and `openStatusBoard` passes the recorder through to the push. With a backoff wait added on the landed verdict, both rows failed with `[1s]`.
- No signature or production behaviour changed. The temporary breaks in `replay.go`, `destroy.go` and `pushclassified.go` are absent from the `git diff` taken after they were restored.

Tool calls: none.
