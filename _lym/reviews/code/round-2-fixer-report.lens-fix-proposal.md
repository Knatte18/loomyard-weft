```yaml
lens: fix-proposal
outcome: reported
```

1. LOW — `internal/farmserve/namespace_linux.go` (`LimitCoreDumps(opts.StandIns)`) and `internal/farmserve/launch.go:49`
   - **Summary:** The runner now reads "non-root mode" from `StandIns`, a flag documented only as "bind-mounts each path of Steps.ReadOnly onto itself … so a test directory stands in for a disk mount".
   - **Evidence:** `launch.args` sends `-stand-ins` exactly when `l.nonRoot` is true, so the two agree today.
   - **Evidence:** The `StandIns` doc does not say it also decides the core-limit fallback, so someone who changes `StandIns` later breaks the fallback unnoticed.
   - **Suggested change:** Add a sentence to the `StandIns` doc, or rename the field.

2. LOW — `internal/farmserve/doc.go:21` against the new fail-on-EPERM path in `cmd/lymfarm/main.go`
   - **Summary:** The doc says "A server that cannot mount the root, such as one not run as root, serves without it."
   - **Evidence:** A non-root server without `-test-root` now passes `opts.NonRoot=false` to `LimitCoreDumps`. Under a hard core limit below 1 it exits with the EPERM error before it serves.
   - **Impact:** The only case affected is a non-root server under a hard core limit of 0. It follows the parent's ruling, but the doc's "serves without it" is no longer true there.
   - **Suggested change:** Name the exception in the doc, or accept it as the ruled behaviour.

I found no case where the F2 rewording is wrong. "Another audit architecture", "i386's int 0x80" and "on amd64 a probe row issues an x32 call" match the review's own account of the probe rows.

The F1 change itself holds. A root server and runner never reach the fallback, and the non-root tests pass `NonRootRunnerFlag`. The gate reported tier1 as 79 passed and 2 skipped.

No further tool calls were made.
