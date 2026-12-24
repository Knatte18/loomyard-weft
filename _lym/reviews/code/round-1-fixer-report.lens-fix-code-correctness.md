```yaml
lens: fix-code-correctness
outcome: reported
```

Task: the fix-code-correctness check of the round's fix commits.

no findings

What I ran through:
- **`withoutCode` (F1):**
  - A Go card that names unwritten packages has non-empty `sc.modules`, so `sc` comes back unchanged.
  - A card that names no Go source still gets `noCode`.
  - `--main-packages` with no mains leaves `modules` untouched, so it adds no empty module.
  - The new card assertion failed with the condition removed.
- **`tierRun.noCode` and `runListed` (F3):** `noCode` is set only from `share.noCode`, and `buildOnly` stays false on that path. The new assertion failed with the guard forced true.
- **`rowLiterals` (F5):** the `.js` exemption goes stale with the added line removed, and the guard run failed that way.

Extra tool calls: one, a read of `withMainPackages` in `internal/gatecli/scope.go`, which my context did not show.
I created no throwaway repositories.
