No findings. My task was to check the correctness of the changed `CardPackages` drop logic, `writtenRefs` and the new test row.

I ran these inputs through the changed code by hand:
- **Delete `internal/gone/gone.go` plus Move `internal/gone/gone_test.go`, directory absent:** `removedFrom` is true, `writtenTo` is false because both groups are excluded, and `holdsGo` is false. The entry drops, as the first existing row wants.
- **Move source whose directory holds `disk.go`:** `holdsGo` is true, so `removedPackage` is false and the entry stays.
- **Delete `old.go` plus Create `new.go`, directory absent:** `writtenTo` is true, so the entry is not dropped. `NamesGo` is true, so it is kept. The fixer's red-check showed this row fails with the `writtenTo` guard removed.
- **Rename inside one directory:** the New side is in `writtenTo`, so the entry stays.
- **A later card writes into a directory an earlier card emptied:** `writtenTo` spans all cards, so the entry stays.
- **Non-Go Edit in a removed directory:** the entry still drops through the final `NamesGo || holdsGo` clause.
- **`os.ReadDir` fails on a directory:** `holdsGoFile` returns false, which matches the package's existing error-as-false reading.
- **`isDir` removed:** `os` is still imported and used by `holdsGoFile`. The `isDir` removal leaves no other caller, and the gate was green over `planparser` and `gatecli`.

`writtenRefs` walks `TargetGroups` the same way `CardTargetDirs` does, minus Delete and Move, so its set matches the entries the drop considers.

Tool calls made: none. The context already held every changed file, the gate result and the red-check output. No throwaway repository was created.
