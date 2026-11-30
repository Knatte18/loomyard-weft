```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of this round's change set.

no findings

Traced:
- **F2 locks:** a lock failure sets nothing. A dirty refusal keeps the locks until `readWeftDirty`. Every other replay result releases at once, and `runPull` releases anything still held.
- **F6 warning:** `snapshot.Pull` is current when `FieldWarpFetch` is read, and the warning is emitted once, only on the two warned-past paths.
- **F3 refusal class:** the push's refused retry returns through `errOf` with no record and no wait. `judgeRetry` is the only rule I found that treats `OutcomeFailed` differently from other non-done classes.
- **Tests:** the parent's red runs show the added or moved assertions failing with their code broken.

Tool calls: none.
