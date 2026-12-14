```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes, one concrete case at a time.

**Per function or branch: the case I ran, and whether it is correct**

1. **`TestCrossCompileLinux`, skip branches (no `go` on PATH; not linux/amd64 with `CC` unset).** Case: a non-linux host with `CC=""`. It skips before `heavyMemoryTurn.Lock()`, so the lock is never held. Correct.
2. **`TestCrossCompileLinux`, lock and deferred unlock.** Cases: the build fails, and the build succeeds.
   - A failed build calls `t.Fatalf`, which runs `runtime.Goexit`; the deferred `Unlock` still runs, so no waiter is stranded. Correct.
   - A successful build unlocks on return. Correct.
3. **`TestCrossCompileLinux`, the `-ldflags=-w` build.** Cases: the inherited tier `GOFLAGS` (`-trimpath -p=16 -timeout=20m -parallel=12`, from the kill log header), and a `GOFLAGS` that already carries `-ldflags`.
   - `-ldflags=-w` applies to every package `./...` matches, which includes every main package, so every link omits DWARF.
   - Linking still runs, so a link failure such as an unresolved cgo symbol still fails the test.
   - A command-line `-ldflags` overrides one in `GOFLAGS`. Correct.
4. **`TestTestOnlyCode_…`, the lock, `SetGCPercent` and Cleanup sequence.** Cases: a normal pass, a `t.Fatalf` inside `unreachableProductionFunctions`, and `GOGC=off`.
   - The Cleanup is registered right after `Lock` and `SetGCPercent`, and nothing between them can fail.
   - On `t.Fatalf` (Goexit), the Cleanup still runs: it restores the previous GC target, frees OS memory and unlocks.
   - With `GOGC=off`, `SetGCPercent(25)` returns -1. The Cleanup restores -1, so the process is left as it was. Correct.
5. **`TestTestOnlyCode_…`, when the Cleanup runs.** Case: a parallel top-level test with no subtests. `t.Cleanup` runs when this test completes, not when every parallel sibling completes. So `FreeOSMemory` and `Unlock` happen at the end of this test, after its frame (the SSA program, `initial`, `ssaPackages`) is unreachable. The forced collection can reclaim that memory. Correct.
6. **`heavyMemoryTurn` across the two tests.** Cases: cross-compile locks first (the order the local tier1 log shows: `CONT TestCrossCompileLinux` at line 852, then `CONT TestTestOnlyCode…` at 907), and the reverse order.
   - Each test holds the mutex over its own heavy span only. Neither waits on anything the other produces, so there is no deadlock in either order.
   - A blocked test occupies one `-parallel` slot (12 on the tier) while it waits, which costs throughput only. Correct.
7. **`memoryturn_test.go` compiles on every OS.** Case: a Windows build, where `testonlycode_linux_test.go` is excluded. The file has no build constraint, and `crosscompile_test.go` still uses the variable. Even unused, a package-level variable compiles. Correct.
8. **`testOnlyCodeGCPercent` constant.** Case: the value 25 passed to `SetGCPercent`. It is a valid positive target. Correct.

**Findings**

None. I found no wrong result, swallowed error or inconsistent state on any path.

Outside my lens, one sentence: the comment at `cmd/lym/crosscompile_test.go:53` says DWARF is "the largest share of a link's memory". The commit message's own figures (789 MB to 629 MB) put it at roughly 20%, so the claim needs a check by the lens or handler that owns comments.

Tool calls: none. Everything the procedure needed was already in the inherited context. I created no throwaway repositories.
