```yaml
lens: fix-code-correctness
outcome: reported
```

**MEDIUM — `internal/battencli/wire.go`, `Spawn` seam (`exec.CommandContext(ctx, exe, ...)`, F2 fix).**
- **Summary:** the fix may not free the driver lock after a cancel, the outcome F2 asked for.
- **Evidence:**
  - `cmd.Stdout` and `cmd.Stderr` are a `bytes.Buffer`, not an `*os.File`, and the seam sets no `cmd.WaitDelay` (the grep for `WaitDelay` in wire.go returned nothing).
  - Go copies a non-file stdout through a pipe goroutine. After the context kills the bootstrap child with SIGKILL, `cmd.Run()` still blocks until every holder of that pipe closes it.
  - The child is a loom bootstrap that starts agent sessions and other descendants. If any of them holds the pipe, `Run` does not return and the pass keeps the driver lock, as before the fix.
  - `CommandContext` kills only the child's pid. The group signal that a cancel's End used to send to a separate batten process no longer reaches the child's unregistered descendants.
- **Fix:** set `cmd.WaitDelay` (a few seconds) so `Run` returns after the kill.
- **Not verified:** that the descendants hold the pipe, and that the seam's `ctx` is the pass's context. The `Spawn` call sites (`internal/battenshed/innerrun.go:511`, `:1088`, `innerrun_binaryrestep.go:137`) pass a `ctx`, but I did not trace where it comes from.
- **Untested:** no test covers this change.

**LOW — same line, behaviour change for a hand pass.**
- A hand-run `lym batten run` now also kills its bootstrap child when its context is cancelled. Before, the child was never tied to a context.
- Probably intended, but the F2 fix text only argued the in-process case.

The other changed branches ran clean on concrete inputs. I found no wrong result and no caller left broken:
- `setGateSlug`, `endPassOnCancel`, `driverStep` and `runStep`.
- `inProcessPassOf` and its placement ahead of `liftUnsparedChild`.
- The `heldExits` store, read, delete and prune paths in `spawn`, `triggerFor` and `drivePasses`.
- `passErrorText(printed, code)`. Its only non-test caller was updated, and the fallback text applies to any non-zero code with no output.

The new tests are sound. The fixer's red-checks showed each test failing with its defect in place. I also see no gap in `TestInProcessPassOf`'s rows.

I created no throwaway repositories.

Tool calls:
1. Ran grep for `Spawn(ctx` call sites in `internal/battenshed`, and for `WaitDelay` in `internal/battencli/wire.go`. My context showed neither the `Spawn` call sites nor whether the committed `wire.go` sets `WaitDelay`.
