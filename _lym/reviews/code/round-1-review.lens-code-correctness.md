```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: run each function, branch and error path the diff adds or changes with a concrete input, and report what comes out wrong.

**Functions and branches run (case → verdict)**
- `runSession.run`, key check (`runsession.go:71-74`): key `"a/b"` and key `"call"` with `Commands == []` → key dropped, run neither reuses nor keeps. Correct.
- `runSession.run`, reused branch (`runsession.go:90-93`): kept key, Commands `[build, test]` → runner gets `[test]`, BuildKey cleared, so no second keep. Correct.
- `runSession.run`, keep after `runCommands` (`runsession.go:94-97`): ctx cancelled mid-run after the runner renamed `build` → the runner is its PID namespace's init and has exited (`endRunner` waits), so no process still writes the copy. A whole copy is kept, a partial `build-incoming` is not. Correct.
- `runSession.run`, `own` failing after a reuse → no result; only effect is that `markUsed` already ran. Correct.
- `keepBuild` (`runsession.go:104-110`): no `build` entry → nothing kept, correct. `build` replaced by the run user with a symlink or a file → `os.Stat` follows the link, succeeds, and the entry is moved into the store. Defect, see F2.
- `layOutTree`, kept key with a base tree and pack → pack and tar read into `io.Discard`, `InitEmpty` re-initialises the copied `.git`. Correct.
- `layOutTree`, drain error after a reuse → no result. Correct.
- `layOutTree`, ctx ended during `copyTree` → the copy has no context and runs to its end; then `ctx.Err()` is checked. Correct but slow to cancel; not filed.
- `layOutTree`, `layOut` error with `emptyDir` also failing → error logged as "builds again", then the sent tree is unpacked over a partly filled dir. Defect, see F1.
- `buildStore.layOut`: missing key → `(false, nil)`. `Stat` error other than not-exist → error, then fallback. Copy failure → `emptyDir`, then fallback. Correct, apart from F1.
- `buildStore.keep`: first keep → rename, then `markUsed`. Second keep onto a non-empty kept dir → ENOTEMPTY, which Go's `Errno.Is(fs.ErrExist)` matches, so the first build stays. `MkdirAll` failure → logged. Correct.
- `keepBuiltTree`: copy error → `RemoveAll(incoming)`. Owner-unreadable file (mode `0200`) under a non-root runner → `os.Open` fails, nothing kept, later run builds. Timeout reached during the copy → the copy finishes, the loop breaks, run reads as timed out. Overdue kill mid-copy → `build` never named, nothing kept. Correct.
- `copyTree`: existing `dst` → `MkdirAll` no-op. Read-only dir `0555` → copy is `0755` (documented). Socket or FIFO → skipped. Inner symlink → `fslink.CreateFileLink` with parent made. Root that is a symlink → `CreateFileLink(dst)` refuses because `dst` exists, so nothing is written through it. Correct.
- `copyFile`: source mode `0400` → `O_CREAT` returns a writable fd, then `Chmod` and `Chtimes`. Partial copy on an `io.Copy` error → caller removes it. Correct.
- `emptyDir`: returns joined errors. Correct; its caller's handling is F1.
- `buildStoreItems`: missing store dir → nil. Hub dir removed during the walk → skipped. Symlink entry → 0 bytes, Lstat mtime. Correct.
- `removeItem(itemKeptBuild)`: `RemoveAll`; every copied dir is `≥0700`. Correct.
- `sweep`: `builds/` is neither a shared dir nor the tree store, so it is removed. Matches the docs.
- `gaterun.RunAttempt`, `FirstPassed`:
  - first command exits 1 → not called;
  - exit 0 but guard stopped → not called;
  - exit 0 after the bound expired → not called;
  - shell did not start → refusal returned before the hook.
  
  Correct.
- `runRequest` (`runner.go:184-187`): hook set only for a non-empty BuildKey, and the server clears the key on reuse. Correct.
- `farmRunRequest`: zero `farmBuildStep` → empty key. Build with a command → key sent. Correct.
- `farmBuild`: `buildsFirst` false → zero step; otherwise `{cfg.Build, callID}`. `callID` `"<nanos>-<pid>"` matches `buildKeyPattern`. Correct.
- `runFarmAttempt`, reuse:
  - `finished && BuildReused` → build dropped from `commands`, reuse line appended to the log;
  - unfinished → `BuildReused` ignored;
  - refusal with `BuildReused` → still no verdict;
  - `sentBase` left empty on reuse, so the follow-up lease lists no base it did not send, which is conservative and correct.
  
  `timeout` still includes the build's minutes, a looser bound; not a wrong result.

**Findings**

F1. LOW, design. `internal/farmserve/runsession.go:137-141` with `internal/farmserve/buildstore.go:132-134`.
- When copying a kept build fails and `emptyDir` also fails, `layOut` returns the joined error but leaves `dir` partly filled, breaking its own contract ("A copy that fails leaves dir empty again").
- `layOutTree` only logs "so the run builds again" and goes on to unpack or check out the sent tree over the leftover kept files.
- The run then builds and tests a tree mixed from the kept build and the sent tree.
- Fix direction: when `emptyDir`'s part of the error is non-nil, fail the lay-out (return the error) instead of falling back.

F2. LOW, design. `internal/farmserve/runsession.go:104-109` with `internal/farmserve/buildstore.go:147-156`.
- `keepBuild` checks `build` with `os.Stat`, which follows a symlink, and `keep` renames whatever entry is there into the store.
- The run user's later commands own the run dir and can replace `build` with a symlink or a regular file. The store then keeps a non-directory under the call's key.
- Every later run of the key then fails its lay-out: `copyTree`'s root is a symlink or file, and `CreateFileLink` or `O_EXCL` refuses the existing `tree`.
- Each such run then builds and tries to keep again, which `rename` refuses with ENOTDIR or ENOTEMPTY. Nothing is kept for the rest of the call.
- No server write escapes through the entry, because `CreateFileLink` refuses an existing `tree`.
- Fix direction: use `os.Lstat` and keep only a real directory.

Tool calls:
1. `runner.go` lines 115-185 and `gaterun/attempt.go` lines 100-175: the manifest held only grep lines of `runner.go`, and the attempt loop around `FirstPassed` beyond the diff hunk was not in context.
2. `gatecli/farmattempt.go` lines 486-560: the result handling after the reuse branch (`noVerdict`, `finishTierRun`, `sentBase`) was only partly in the diff.

No throwaway repository created.
