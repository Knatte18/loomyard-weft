```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 (`staleHub` doc) and F2 (`_lym/landing/summary.md` bullet) changes.

Unchecked finding sets: none. For F1, the package grep found no other sentence claiming every test copies the hub, or counting templates. For F2, the only `TestEnsure_*` tests with hub-copying subtests are the two the bullet names.

1. **LOW**: `_lym/landing/summary.md`, "## Design decisions", first bullet, "A fold would also save the setup that subtests repeat on their own copies."
   "also" has nothing to refer to. The edit removed "So folding the tests of one hub into a flow saves about one process per test." The preceding sentence now says only that a copy starts one git process, never that a fold saves it. A reader therefore doesn't get the first saving the finding asked to have counted alongside the setup. Restating that a fold saves that one process per test or subtest would fix it.

Tool calls:
1. `grep` over `internal/hubreconcile` for consumer and template claims, `t.Run` and `newStaleHub`: my context held only `ensure_integration_test.go`, not the package's other test files.
