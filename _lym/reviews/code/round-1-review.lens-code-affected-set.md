```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, find everything outside the touched lines that it forces, and say whether that is covered.

**Per change, the set found:**
- **`MountSteps.OwnedCopies` field, `runnerFlagOwnedCopy`, `ParseRunnerArgs` and `modeArgs`:** server and runner are the same binary, and `cmd/lymfarm/main.go:288` calls `ParseRunnerArgs`.
  - `probe.go:227` runs `probeArgs()`, so the start probe now also takes the owned-copy step. That is consistent: the probe checks that the steps work.
  - Both flag ends are updated. No test asserts the runner's argument list. Covered.
- **`DefaultMountSteps` now carries OwnedCopies:** read by `cmd/lymfarm/main.go:253`, and by `internal/farmwire/route_enforcement_test.go:49`, which checks `.Masks` only and is unaffected.
  - `pattern/PATTERN-gate-farm.md:16,23` describes masks only and makes no claim the new step breaks. Covered.
- **Serve-mode flag `-test-owned-copy`:** `main.go:222–231` wires it. The command doc at `main.go:62–66` gains a line for it, and the replace-the-defaults path at `main.go:272` covers it. Covered.
- **`PrepareRunNamespace` doc and `doc.go:249–254` step description:** both updated. `doc.go:250` still speaks of masks only, which stays correct. Covered.
- **`readOnlyRemounts` behaviour (`named`):** its one caller is `PrepareRunNamespace`. The test table at `namespace_linux_test.go:54` gains a row. Covered.
- **`maskSize` constant, now also sizing the owned-copy tmpfs:** its doc at `namespace_linux.go:27` says "the size of each empty tmpfs laid over a masked path". The diff left this wrong (finding 1).
- **Repository rule documents:** `docs/research/gate/septim-farm-study.md` cites the ssh_config man page only and states nothing the diff contradicts. The directive declares no PATTERN changes, so there is nothing to land.
- **Commit message:** it has no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
- **Repository rule `PATTERN-code-conventions`:** `"/etc/ssh/ssh_config.d"` appears once in production code, in `launch.go:46`, next to the existing inline mask literals. Its appearance in `rootOwnedFile` is a list of candidate directories in a test, not the same reference repeated. No finding.

**Findings:**

1. **LOW, consistency, `internal/farmserve/namespace_linux.go:27`.** The `maskSize` doc comment now understates what the constant sizes. It says "the size of each empty tmpfs laid over a masked path", but `coverWithOwnedCopy` also uses it for the owned-copy tmpfs, which is neither empty nor over a masked path (evidence: `namespace_linux.go:133`).
   - Fix: reword the comment to cover both uses, or give the copy tmpfs its own constant.

Tool calls:
1. Grep for callers, tests and docs of `maskSize`, `modeArgs`, `ParseRunnerArgs`, `probeArgs`, `readOnlyRemounts` and `DefaultMountSteps`, plus markdown naming mount steps. My context had the definitions but not their other readers.
2. Grep of `PATTERN-gate-farm.md`, the septim study and the `cmd/lymfarm/main.go` doc and flags, to check the rule documents and the command doc the first search pointed to.

No throwaway repositories created.
