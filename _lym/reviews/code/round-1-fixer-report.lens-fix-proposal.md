```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal check of F1, the only finding fixed as proposed (F2 is `decision`-class and was left alone).

no findings

I could not build a case where adding `tenting` to `wantLocalDenied["shuttle"]` is wrong:

- The order `deny_python, run_dir, tenting` passes the `slices.Equal` comparison in the gate run.
- With `tenting` reclassified as `CategoryNone`, the test failed at `configreg_test.go:285`.
- The search found no second Go or prose copy of shuttle's denied-key list; its only other hits are recorded command logs under `docs/research/turns/`.

Throwaway repositories created: none.

Tool calls:
- `git grep` for the denied-key list and `LocalDenied` references: my context held only a filtered grep for lines naming both `deny_python` and `run_dir`.
