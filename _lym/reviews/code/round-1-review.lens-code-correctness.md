```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through concrete inputs.

**Function and branch list**

1. `cappedRedundancyCommand`, environment without the mark (`HOME=/home/u`): returns `/opt/testtiming` with the same arguments, the environment plus `LYM_TESTTIMING_REDUNDANCY_CAPPED=1`, and this process's streams. Correct.
2. `cappedRedundancyCommand`, environment holding `...CAPPED=1`: returns nil, and `runRedundancy` runs in place. Correct.
3. `cappedRedundancyCommand`, environment holding `...CAPPED=0`: the exact-entry match misses, so the run starts again and appends a second entry. `exec` keeps the last duplicate, so the child sees `=1` and does not restart again. Correct.
4. `cappedRedundancyCommand`, empty or nil environment: `slices.Clone(nil)` plus the mark gives `[mark]`. The child then runs with only the mark (no PATH or HOME), but the real caller always passes `os.Environ()`. Correct for the real input.
5. `runRedundancyCapped`, `os.Executable` fails: wrapped error, exit 1. Correct.
6. `runRedundancyCapped`, scope host, the kernel kills the capped process itself at 8 GiB: `killed=true` and the scope is emptied. It reports the cap kill and that no report was written. Correct.
7. `runRedundancyCapped`, scope host, the kernel kills a child of the capped process (the timing `go test`): **wrong**, see F1.
8. `runRedundancyCapped`, scope host, the kernel kills a `go build` of a coverage binary: **misreported**, see F2.
9. `runRedundancyCapped`, the scope never ran the command (`ErrMemoryCap`): falls to the last branch and returns a wrapped error, exit 1, with no silent uncapped fallback. Correct.
10. `runRedundancyCapped`, the capped run exits 1 because a package failed: "exited with 1", and the outer exits 1. Correct.
11. `runRedundancyCapped`, the capped run ends on a signal other than SIGKILL (SIGTERM sent to it alone): `ExitCode()` is -1, so the message reads "exited with -1". See F4.
12. `runRedundancyCapped`, fallback host, the capped run passes `RLIMIT_DATA`: the Go runtime's "out of memory" fatal error exits 2, with `killed=false`, so it reads "exited with 2". The exit code reaches the caller, but it is never named as the cap. Covered under F2's fix.
13. `runRedundancyCapped`, only the outer process is signalled (SIGTERM or SIGKILL): **state left behind**, see F3.
14. The `main.go` switch: `-redundancy` now goes through `runRedundancyCapped`, and `exportTierSelection`'s `os.Setenv` reaches the child through `os.Environ()`. Correct.

**Findings**

- **F1 — BLOCKING, design, `cmd/testtiming/redundancy.go:230`.** A kill at the cap of a process inside the capped tree is swallowed, and a report that has lost sections is written with exit 0.
  - `proc.RunMemoryCapped` drops `treeKilled` (`internal/proc/memorycap.go:36`), so the outer sees only `killed`.
  - The kernel's OOM killer picks the largest process in the scope; take the timing `go test -json` run.
  - `runPackageTimings` swallows that run's `*exec.ExitError` from a signal (`redundancy.go:471-473`) and returns partial results.
  - Every target package with no result is then marked `noTests` (`redundancy.go:332-333`), and the splice deletes its section (`splice.go` `case m.noTests`).
  - The capped run exits 0. `runMemoryCapped` returns `killed=false` with a nil error once `oomKilled` (`memorycap_linux.go:307-315`), so `runRedundancyCapped` returns nil.
  - The result is a corrupted tracked report with exit 0, after a kill that only this change's cap causes.
  - The change description's "When the capped run is killed, as at its cap, the outer process reports it and exits 1, and no report is written" does not hold here.
  - Fix: report a kill anywhere in the tree, for example through `proc.RunScopedVia`'s `treeKilled` or by exposing it from `RunMemoryCapped`. Also make `runPackageTimings` fail when `go test` ends on a signal instead of returning partial timings.
- **F2 — MEDIUM, design, `cmd/testtiming/redundancy.go:232-238`.** A cap kill of a coverage-binary `go build`, or a `RLIMIT_DATA` allocation failure on the fallback host, is reported as an ordinary non-zero exit and never named as the cap.
  - `BuildBinary` fails, the package gets an error section, and the capped run writes the report and exits 1 (`redundancy.go:340-345, 365-366`).
  - The outer then says only "exited with 1", because `treeKilled` was dropped, as in F1.
  - The operator cannot tell the cap from a real build failure.
- **F3 — MEDIUM, design, `cmd/testtiming/redundancy.go:254, 230`.** Signalling only the outer process leaves the capped measurement running unattached.
  - The child is a plain `exec.Command`, not tied to the parent's life, although `proc.StartTied` exists (`internal/proc/tied.go`). The outer forwards no signal.
  - On SIGTERM or SIGKILL of the outer, in both the scope and the fallback path, the capped run keeps the machine-wide lock and its gate slot (`redundancy.go:299-304`). It writes to the terminal for the rest of its run, and nothing reports how it ends.
  - Before this change, ending the one process freed the lock at once.
  - A terminal Ctrl-C still reaches both, since they share the foreground process group.
- **F4 — LOW, design, `cmd/testtiming/redundancy.go:236-238`.** A capped run that ends on a signal other than SIGKILL is reported as "exited with -1". The message should name the signal from `exitErr.ProcessState`.

Tool calls (1):
- I grepped `lymtemp` and `main.go` for environment reads and writes, and `splice.go` for its `noTests` handling. My context did not show whether the child inherits the tier environment or what a `noTests` package does to the spliced report.

I created no throwaway repositories.
