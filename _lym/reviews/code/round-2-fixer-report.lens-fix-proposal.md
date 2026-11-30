```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens on F12, the one finding fixed as proposed (name the refitted `dag` config keys in full).

no findings

- Each full key written matches a real path under `profiles.dag.weights` in `internal/batcher/template.yaml`.
- The longer names leave no changed line over the length limit.
- The reworded `doc.go` sentences claim the same as the originals.

Outside this change set: earlier paragraphs of the `internal/batcher/doc.go` package comment still name `orientation`, `batch_growth` and `write_per_card_line` bare. The fix neither touched them nor made them worse.

Tool calls: none.
