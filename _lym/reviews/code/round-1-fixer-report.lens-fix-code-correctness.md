```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fix for code correctness. I found no broken caller or wrong result on the single-machine paths, and no added test that passes with its defect in place. Two LOW findings, both from reading the code, neither reproduced:

1. **LOW**, `internal/boardengine/foreign.go`, `RefreshForeignWaits`, the `writeForeignMarks` call after `boardCriticalSection`: clearing `RenderOwed` happens outside the board lock, so it can erase another process's owed render.
   - Dobby A saves, renders and releases the lock.
   - Dobby B takes the lock, writes new marks with `RenderOwed: true`, and its render fails.
   - A then writes its older marks with `RenderOwed: false`.
   - The retry F2 asked for is lost, and B's unread marks are overwritten with A's. The window is narrow.
   - Writing the cleared marks while still holding the lock, or only clearing when the stored marks are still A's, would close it.

2. **LOW**, `foreign.go`, `Refreshed` with the record now in `board.json`: only `done` is monotonic; `gone`, `open` and the handle are overwritten by whichever machine refreshed last.
   - Two machines drive the same hub, and each has its own clone of hub `ten`, one of them stale.
   - The stale one records `gone` or an old handle and pushes; the other rewrites `open` or the new handle after pulling.
   - The tracked record and README then flip, with a commit each time.
   - Before the fix each machine's view stayed in its own cache.
   - The new doc sentence in `internal/boardengine/doc.go`, "every machine judges and names the wait alike", holds only when the clones agree.

No tool calls made and no throwaway repositories created.
