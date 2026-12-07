```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 and F2 changes.

no findings

- The reworded sentence under `## Design decisions` in `_lym/landing/summary.md` matches `writeToolchainRoot`: `keep` drops written paths from the tree. It agrees with the rest of the summary.
- The `Root-Cause:` trailer on the empty commit agrees with the summary's opening, the body of 8e9ac77d2 and the `writtenPrograms` doc comment in `node.go`.

No further tool calls and no throwaway repositories.
