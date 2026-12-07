```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find everything outside the changed lines that calls, reads, asserts or describes it, and report each member the diff leaves wrong.

**Affected set per change**

1. **`NewShellChild` drops `coreDumpsOffPrelude` and calls `limitCoreDumps` instead (`internal/gaterun/child_unix.go`).**
   - Callers: `internal/gaterun/command.go:98` (`RunCommand`, used by tiers and red-first attempts), `internal/gatecli/build.go:54` and `internal/gatecli/redfirstcheckout.go:314`. All are covered and need no change.
   - Windows: `NewShellChild` in `internal/gaterun/child_windows.go` had no prelude and is unaffected. Covered.
   - Docs: `internal/gaterun/doc.go:58-63` and `internal/gatecli/doc.go:810-812` are both updated. The removed farm-server line was correct to remove, since the farm's limit comes from `farmserve.LimitCoreDumps`, not the prelude. Covered, with one NIT (F3).
   - Farm: `internal/farmserve/doc.go:271-283`, `sandbox_linux.go` and `sandbox_filter_linux.go` already set 1 and skip `RLIMIT_CORE` setrlimit. `limitCoreDumps`'s Setrlimit on the farm is skipped and returns success, so nothing there goes stale. Covered.
   - Tests that assert the prelude: only `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff`. Updated. The removed command-line assertion checked the prelude, which no longer exists, so it is not a loosened check. Covered.
   - Tests whose spawned shells inherit the process-wide limit: `internal/gatecli/exitcode_integration_test.go:31-38` (`TestExitCodeOf`, tier 1, parallel, same package) runs `exec.Command("sh", "-c", "kill -SEGV $$")` and `kill -ABRT $$` in the test process. **Left wrong** (F1).
   - `internal/gaterun/attempt_integration_test.go:97` (`kill -ABRT $$`) goes through `RunCommand` → `NewShellChild`, so it starts under 1 byte. Covered.
   - Rule documents: no PATTERN entry names the ulimit prelude; `PATTERN-child-processes` and `PATTERN-farm*` are untouched by the semantics. The rubric's "Declared PATTERN changes landed" check raises nothing: this round's directive declares no PATTERN changes.
   - Commit `4b0d902b7` carries a `Root-Cause:` trailer naming the defect the diff removes, the prelude's 0 limit under a piped `core_pattern`. Holds.

2. **`lym gate report` adds the `calls` key (`internal/gatecli/report.go`).**
   - Readers of the envelope: none outside gatecli. `lym gate report` hits elsewhere are the unrelated verify-gate report of `websterengine`, and no stencil, spec or skill lists the report's keys. The change only adds a key, so it is covered.
   - Docs: the help text at `report.go:48`, the `runReport` doc and `internal/gatecli/doc.go:950-954` are all updated. Covered, with one LOW (F2).
   - Test: `TestGateReport` is extended. Covered.
   - Commit `7479556e6` adds a feature, so it needs no trailer.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/gatecli/tierrun_spawn_test.go:282-283` and `:310`.
  - Summary: `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` lowers the shared test process's soft core limit to 0. Its doc says "it touches no other test's state, since no test relies on that limit", which is false. `TestExitCodeOf` runs in parallel in the same package and tier and starts `sh -c 'kill -SEGV $$'` and `kill -ABRT $$` straight from this process. It now inherits 0 rather than the 1 byte the gate's shell handed down. On a machine that pipes cores to systemd-coredump, any of those shells that starts before a row's `NewShellChild` raises the limit back to 1 brings back the dash SEGV/ABRT dump pairs the board entry reports.
  - Evidence: `internal/gatecli/exitcode_integration_test.go:31-38`, `tierrun_spawn_test.go:310`, `/proc/sys/kernel/core_pattern` (`|/usr/lib/systemd/systemd-coredump …`).
- **F2 — LOW, consistency.** Location: `internal/gatecli/doc.go:952`, and the commit message of `7479556e6`.
  - Summary: the doc says "The run records live in the hub's gate run directory, so a landed task's counts outlive its worktree" with no qualifier. Outside a hub, `runLogDirOf` puts them in the worktree's own wait directory, where they do not outlive it. The text should open with "Inside a hub".
  - Evidence: `internal/gatecli/report.go`, `runLogDirOf`.
- **F3 — NIT, consistency.** Location: `internal/gatecli/doc.go:810-811`.
  - Summary: "every shell starts under a soft core file size limit of 1 byte … So no child … leaves a core dump or wakes a crash handler" is not true under a hard limit of 0. There `limitCoreDumps` sets the soft limit to 0, at which a piped dump still runs the helper. `child_unix.go:39` states that case; the package doc does not.
  - Evidence: `internal/gaterun/child_unix.go:49`.

**Tool calls**
1. Grep over the repo for ulimit, core-dump and core-limit wording in Go, markdown and YAML: the manifest held no search of docs and specs outside the two changed packages.
2. Grep for readers of `lym gate report` and gate report in docs, stencils and Go: the manifest held no search for consumers of the report envelope.

I created no throwaway repositories.
