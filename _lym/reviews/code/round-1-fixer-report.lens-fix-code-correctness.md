```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over commit `e704babd2`.

no findings

I walked these paths and none gives a wrong result:

- **HEAD moved before or during the build, or during the gate:** `signRelease` checks `head` ahead of the stamp checks. `writeRelease` returns the error unwrapped, so `errors.Is` in `run` matches and the deploy exits 0.
- **A failing call:** a failed `rev-parse` or any other `writeRelease` error still exits non-zero.
- **Callers of the changed signatures:** `writeRelease` has its one caller updated, and the only remaining `signRelease` test call sets `head`.
- **Tests:** the parent's red-check showed both changed tests failing with their code broken.

Outside the findings bar: no test reaches `run`'s wiring, so passing `source.commit` as `head` would still pass every test. The fixer-report could say so, since the F1 fix allows testing only the pure check.

Tool calls made: none.
