```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by the F2, F3 and F4 fixes.

no findings

- **F4 cleanup, normal end:** the last start leaves `tenter` as a hard link of `kept`. `os.RemoveAll(tenter)` drops that name and `os.Rename(kept, tenter)` restores the copy, leaving no `.kept` name.
- **F4 cleanup, failure paths:**
  - If `writeStart` fails on its first call, `tenter` is absent. `RemoveAll` returns nil and the rename restores it.
  - If it fails later, `tenter` is a script or a hard link, and the same two steps restore it.
  - A skip or a failed first rename happens before the cleanup is registered, so there is nothing to restore.
- **F4 ordering:** the cleanup runs when the subtest ends, before the next sequential subtest starts.
- **Assertions and callers:** no assertion or signature changed. The other edits are comments and pattern prose.

No tool calls made.
