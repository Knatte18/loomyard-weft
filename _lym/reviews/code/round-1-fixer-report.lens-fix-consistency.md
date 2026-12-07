```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1/F2 change set.

no findings

- Call 1: grepped code, patterns and docs for the removed symbol and file names and for pseudo-terminal and pty-harness references, because my context did not show whether other references existed. The headers that point at the pty harness in `attachgeometry_integration_test.go` still hold, and nothing refers to the deleted `terminal_*_test.go` files.

No throwaway repositories were created.
