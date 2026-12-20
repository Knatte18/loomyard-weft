```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

no findings

The only committed code change is the assertion added to `TestAsker` in `internal/orchroute/asker_integration_test.go`:
- It removes the record from `BoltDir`, which is where `FixedStrandName` reads it, in the test's own hub copy.
- It runs after the table's subtests, none of which are parallel.
- It failed with the `!found` refusal disabled and passed with it restored.
- The temporary break in `walk.go` is gone: the diff before the commit showed only the test file.

Tool calls: none.
