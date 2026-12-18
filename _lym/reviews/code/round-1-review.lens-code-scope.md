```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points it builds, and each Goal point to the changes that build it.

**The Goal's points** (the decision record has no `Added after Discussion` entries):

- **G1:** the git shim root `git-shim` exists in the private home tmpfs, and the probe prints `-` for an existing directory, so `writableOf` counts it without comparing it to the host. The fix is to compare that write with the host directory, so tented starts under the shipped policy are no longer refused.
- **G2:** `~/.local/state/lym` itself is guarded and writable inside the tent the same way. A fix must cover every existing guarded directory and what the walk beneath it finds.
- **G3:** the refusal text and its way forward are wrong for this case.

**Changes → Goal points:**

- **C1:** `internal/tenting/writeprobe.go` main loop. An existing target now gets `entry_in`, so it prints a device:inode identity, and `beneath` runs whether or not the directory itself is writable. → G1, G2.
- **C2:** `internal/tenting/writeprobe.go` `walk`. It prints a `write <i> <dev:ino> <path>` line for every writable entry, with a stat run and a `-` fallback. → G2 (the walk beneath).
- **C3:** `internal/tenting/writeprobe.go` missing-path branch, `[ -d ] && opens && entry_in` rewritten as `if …; fi`, which changes the script's exit status. → none. C1 does not force this edit, since it does not touch the missing-path line.
- **C4:** `internal/tenting/writeprobe.go` `probeScript` doc and `internal/tenting/tenting.go` `Check` and `writableOf` docs. → forced by C1 and C2.
- **C5:** `internal/shuttleengine/tenter.go` `checkStart` refusal text and `internal/shuttleengine/doc.go`. → G3.
- **C6:** `internal/tenting/agentpolicy_hub_linux_test.go`, which adds `shimRoot` to the guarded paths and the test comment. → forced by C1, as the regression test for G1.
- **C7:** `docs/research/README.md` and the preamble outcome of `docs/research/trial-step3-rerun-cs-sbone.md`. → forced by C1, because PATTERN-research-preamble requires the update when a change acts on a study.

**Goal points → changes:**

- **G1:** C1, C4, C6. Built.
- **G2:** C1, C2. The identity comparison is built, but the outcome is not: the state directory is still counted (finding 1).
- **G3:** C5. Built.

## Findings

1. **BLOCKING · scope · `internal/tenting/writeprobe.go:144-149`, `internal/tenting/agentpolicy_hub_linux_test.go:47-48,79`**
   - **Summary:** G2 is not delivered. `~/.local/state/lym` is still counted as writable, so every production tented start is still refused, now by the generic write refusal in `checkStart` instead of the git-write one.
   - **Evidence:**
     - `tenterreach.go:108` guards `userStateDir`.
     - `grants.yaml:130-131` grants read and write on `${account_dir}`.
     - `claudeengine/doc.go:142` puts the account directory at `claude-tent/<n>` under the per-user lym state directory.
     - The walk beneath the state directory therefore finds the bound host account directory with a matching identity.
     - The diff's own test still wants `stateDir` counted (`agentpolicy_hub_linux_test.go:79`, `want := []string{stateDir, ownPath}`).
     - `tenter.go:230` then refuses any start whose `writable` list is non-empty.
     - The Goal and `trial-step3-rerun-cs-sbone.md` both predict this same refusal for the state directory.

2. **LOW · scope · `internal/tenting/writeprobe.go:147`**
   - **Summary:** the rewrite of the missing-path branch changes the probe's exit status when the last guarded path is an unwritable missing path. That fix traces to no Goal point, and C1 does not force it.
   - **Evidence:** the diff hunk at `writeprobe.go:146-147` and the summary's bullet that the probe script no longer ends with a failing status.

Tool calls: none; my inherited context held everything this lens needed.
