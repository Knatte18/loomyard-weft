```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points and the record's added entry.

**Decisions**
- **G1:** Goal Scope 1. Run the redundancy measurement's own process in a memory-capped scope, so a runaway is killed inside its cap.
- **G2:** Goal Scope 2. The cap and the one-at-a-time rule hold on whichever machine runs the measurement, a farm host included.
- **G3:** Goal closing line. Measure the peak RSS of a loomcli redundancy run before and after, and state both figures in the change description.
- **A1:** Added after Discussion (parent, 2026-12-19), "Peak RSS left unmeasured". Run no measurement; name both figures as unmeasured and give a Check by hand step that names the command.

**Changes, and what each traces to**
- **C1:** traces to G1 and G2. It adds `runRedundancyCapped`, `cappedRedundancyCommand`, `redundancyRunMemory` and `redundancyCappedEnv` (`cmd/testtiming/redundancy.go:38-44`, `:214-258`), and points the `main.go:178` call site at them.
- **C2:** forced by C1. These are the package-doc lines `cmd/testtiming/main.go:75-78`, which describe the cap.
- **C3:** forced by C1. This is `TestCappedRedundancyCommand` (`cmd/testtiming/redundancy_test.go`), the test of the new restart command.
- **C4:** forced by C1. It drops the `cmd/testtiming/redundancy.go` allowlist entry in `cmd/lym/spawnobservability_test.go:107-113`. That file now imports `internal/logger` (`redundancy.go:16`), which makes the entry stale.
- No change traces to nothing, and no `Pattern-Departure:` trailer is present or needed.

**Decisions, and what builds each**
- **G1:** built by C1. On a scope host the restarted process and its whole tree run in a `MemoryMax` scope with `MemorySwapMax=0` (`memorycap_linux.go:59-62`, `:256-316`).
- **G2:** partly built by C1.
  - The one-at-a-time rule holds on every machine. The capped process still runs `holdRedundancyLock` (`redundancy.go:299`).
  - The cap does not hold the same way. On a host without a scope it falls back to `runDataLimited` (`memorycap_linux.go:258-259`, `:391-406`), which limits each process's data segment, not the tree. See F1.
- **G3:** superseded by A1, so it is not built. The parent's added entry replaces the measuring.
- **A1:** built outside the diff, in the change description's `## Check by hand` (`_lym/landing/summary.md:29-38`). It names both figures as unmeasured and gives the `/usr/bin/time -v go run ./cmd/testtiming -redundancy …` command. No code change is needed for A1.

**Findings**

1. **F1 — MEDIUM, scope.**
   - Location: `cmd/testtiming/redundancy.go:220-243` (`runRedundancyCapped`).
   - Summary: G2 asks for "the cap" to hold on a farm host. On a host with no scope it is only a per-process `RLIMIT_DATA` of 8 GiB.
     That limit neither bounds the measurement's process tree nor keeps it out of swap: each go build or test process gets its own 8 GiB, and no kill happens.
     So G2's cap is not built on a farm host in the form G1 defines.
   - Evidence: `internal/proc/memorycap_linux.go:258-259` and `:391-406`; `internal/proc/memorycap.go:79-84` (`MemoryCapCoversTree`: "the cap limits each process alone"); `cmd/testtiming/main.go:75-78`.
   - Fix: either cap the tree on a host without a scope, or have the parent rule that the per-process limit is accepted for G2.

Tool calls: none. Every file and record this lens needed was already in the inherited context.
