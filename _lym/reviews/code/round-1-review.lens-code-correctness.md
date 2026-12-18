```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens on the diff to `internal/planparser/targetdirs.go`, covering `CardPackages`'s remap branch and `isFile`.

**Cases run**

1. **`CardPackages` remap branch, an extensionless file on disk:** `edit("internal/disk/record#")`. `targetDir` gives Dir `internal/disk/record` with namesGo true. `isFile` is true, so dir becomes `internal/disk` and namesGo false. `holdsGo` is true, so the result is `./internal/disk`. Correct.
2. **The same branch, a nested testdata file:** `internal/disk/testdata/record#` remaps to `internal/disk/testdata`. That directory holds no `.go` file, so it drops out. Correct.
3. **The same branch, a Rename's New side** (the reported card-16 shape, `…/testdata/dpkg/neve-status-new#`): the file is on disk after the card runs, so it remaps to `…/dpkg`. That directory holds no `.go` file, so it drops out. The Old side never enters `CardTargetDirs`. Correct.
4. **The same branch, a Move source of an extensionless file:** the file is gone at gate time, so there is no remap. Dir `x/record` has namesGo true, `removedFrom["x/record"]` is true and `writtenTo` is false. `removedPackage` is true, so it drops out. Correct, because the unremapped key matches the key `removedFrom` was filled with.
5. **The same branch, a Delete of an extensionless file:** the entry is DeleteOnly and drops out. Correct.
6. **`removedFrom` and `writtenTo` are keyed by the unremapped dir but looked up by the remapped one:**
   - `deleted("internal/disk/disk.go")` plus `edit("internal/disk/record#")`, with `disk.go` gone at gate time. The remapped entry has namesGo false and holdsGo false, so it drops out. No `.go` file is left, so that is correct.
   - Any remapped entry has namesGo false, so it is kept only when holdsGo is true. holdsGo true forces `removedPackage` false, so the missed `writtenTo` key never changes a result.
   - A missed `removedFrom` key at the parent can only drop a parent that holds no `.go` file, which is correct.
7. **The same branch, an extensionless file at the worktree root** (`LICENSE#`): it remaps to `.` with namesGo false and is listed as `.` only when the root holds a `.go` file. That matches a root `README.md`. Correct.
8. **The same branch inside a nested module** (`tools/x/record#` on disk): it remaps to `tools/x`, which is under module `tools` with relative path `./x`, kept only when `tools/x` holds a `.go` file. Correct.
9. **The same branch, two remapped entries landing on one dir:** `appendPackage` lists the dir once. Correct.
10. **`isFile`:**
    - A missing path: Stat fails and it returns false. Correct.
    - A directory: returns false. Correct.
    - A symlink to a file: Stat follows the link and it returns true. Correct.
    - A permission error: returns false, so the code falls back to the old behaviour. Acceptable.
11. **The same branch, an extensionless file target that is not on disk because another card in the gated set removed or renamed it:** wrong result, see finding F1.

**Findings**

- **F1, MEDIUM, design:** `internal/planparser/targetdirs.go:121-133` in `CardPackages`.
  - **Summary:** an extensionless file target that is no longer on disk at gate time is still listed as a Go package. This happens when a later card in the same gated set deletes it, or renames it as the Old side, while an earlier card writes it as a glyph.
  - **Trace:** with cards `[card1: edit("x/record#"), card2: deleted("x/record#")]`, `targetDir` gives Dir `x/record` with namesGo true from the glyph (`targetdirs.go:412-418`). `isFile` is false because the file is gone, so there is no remap. `removedFrom["x/record"]` is true, but `writtenTo["x/record"]` is also true from card 1 (`targetdirs.go:105-116`), so `removedPackage` is false. namesGo is true, so `./x/record` is handed to `go test` and the gate fails.
  - **Context:** this is the same failure the board entry reports, reached through a multi-card gate (`internal/gatecli/scope.go` `cardPackages(…, ids []string)` passes several cards). The disk check cannot see a file that is gone.
  - **Not new:** the pre-change code behaves the same, so the change does not introduce this. It leaves it open where "a file another card removed" is in the focus.
  - **Evidence:** `internal/planparser/targetdirs.go:105-128` and `:404-419`.

No other correctness findings.

Tool calls: none. Throwaway repositories created: none.
