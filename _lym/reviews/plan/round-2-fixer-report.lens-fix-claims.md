```yaml
lens: fix-claims
outcome: reported
```

No BLOCKING findings. Both claims below are MEDIUM, and the rest checked out.

**1. MEDIUM — `refuseRestart` arguments (card 8, `loom-driver` and `loom-resume` lines).**
- The text says it calls `c.refuseRestart` "with the target run, a buffer for its output writer and `retryStart`" (or `retryResume`).
- The real signature is `refuseRestart(ctx context.Context, out io.Writer, verb string) bool` (`internal/loomcli/ownercheck.go:109`). It takes no run argument.
- It judges `c.location` and `c.runID`, which the earlier `c.arm` call sets. The phrase "with the target run" overstates the call.
- The sentence should say the runner calls it after `c.arm` has set the target run, passing `ctx`, a buffer and the verb name.

**2. MEDIUM — exit holder (card 8, the added sentence before "Each records the outcome").**
- The sentence says the runner passes a context with an exit holder, "built as `clihelp.ExecuteIn` builds one".
- The exit state is unexported in `internal/clihelp/exec.go` (`exitStateFromCtx`, `exitState`). `SetExit` is a no-op when the context has none (`exec.go:94-103`). `ExecuteIn` only calls `RunRootCtx`, so no loomcli code can build one.
- The `RunE` context from `cmd.Context()` already carries it when run through `RunRoot` or `ExecuteIn`, as `resume.go:337` does.
- Claim 2 is not wrong about the buffer. The refusal envelope is written to `out` before `SetExit` (`ownercheck.go:112`), so reading the refusal from the buffer works either way.
- The sentence should say the runner passes `cmd.Context()` and reads the refusal from the buffer.

**Claims that held:**
- `retryStart` and `retryResume` exist (`start.go:163-164`).
- The `start.go:551` and `resume.go:350` citations are correct.
- `resume.go:340-353` takes `loomengine.LoomBootstrapLock(c.location)` as stated.
- `c.ownerOf` is set at construction (`cli.go:225`).
- `c.shedPaths` is set in wire (`wiring.go:394` and `:1336`).
- `refuseOverUnfinishedMerge` takes the lock and releases it on a refusal (`start.go:226-231`).
- `loomengine.IsDriverStrand(name string)` exists (`driver.go:30`). I did not check the `Driver` field edits in cards 6, 7 and 00 against code, since they make no code-behaviour claims beyond that.

**Calls made:**
1. Read `start.go:545-556`, `cli.go:220-230`, grepped `shedPaths`, `ExecuteIn`/`SetExit`, `refuseOverUnfinishedMerge` and `refuseCovered`. My context lacked the code signatures.
2. Grepped the `shedPaths` assignments and read `exec.go:85-105` and `:219-240`. My context lacked where wire sets it and how the exit state is built.

I created no throwaway repositories.
