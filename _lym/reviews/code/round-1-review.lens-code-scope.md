```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal points of the decision record. The record has no `Added after Discussion` entries.

**Decisions (goal points under `## Goal`)**
- **G1: bump tenter.** Bump `github.com/Knatte18/tenter` to `v0.2.0` (commit `fef73e1`).
- **G2: mount tenter.** Mount `cli.Command` under the root as `tenter`, with every verb and flag as tenter defines them. `lym tenter <verb>` must behave exactly as `tenter <verb>`, and lym adds no behaviour except mapping `*cli.ExitError` to its exit status.
- **G3: leave the area alone.** No change to how sessions start; the area keeps calling `Restrict`. If v0.2.0 changed `Restrict` or its config types, the area keeps building and behaving as before.

**Per change**
- **C1:** `go.mod` and `go.sum` bump to v0.2.0 → G1. The module cache's `v0.2.0.info` shows Origin Hash `fef73e1aeb34…` on `refs/tags/v0.2.0`, so it matches.
- **C2:** `cmd/lym/tentermount.go` (`newTenterCommand`, `inTenterMount`, `runTenterMount`), `main.go:427` AddCommand, `main.go:108-110` routing in `run`, and `main.go:318-320` early return in the hook → G2.
- **C3:** `main.go:311`, `tenter` added to the "Available modules" list in Long → forced by C2. `clitree_test.go`'s "root.Long names every mounted module" subtest requires it.
- **C4:** `main.go:6-7`, package doc lines → forced by C2 (doc of the change).
- **C5:** `cmd/lym/clitree_test.go:25-27`, the walk skips the mount → forced by C2. tenter's commands do not carry lym's audience, Use and error form.
- **C6:** `cmd/lym/sandbox_coverage_test.go:90-93`, exclusion entry for `tenter` → forced by C2. `TestSandboxCoverage_AllModulesCoveredOrExcluded` requires every registered module to be covered or excluded.
- **C7:** `cmd/lym/tentermount_test.go`, the test of C2 → forced by C2.
- **C8:** `internal/areacli/show.go:107,114-126`, `areaContract` → G3. v0.2.0 changed `ContractOf`'s signature (it now takes a `NetworkPolicy`), so the area needed this to keep building and keep showing the open network.
- **C9:** `pattern/PATTERN-cli-cobra.md:76-82`, "Mounted tenter command" section → forced by C2 (rule document the mount makes stale).

**Per decision**
- **G1:** built by C1.
- **G2:** built by C2, with C3–C7 and C9 forced. Only partly built; see finding 1.
- **G3:** built by C8. The area still calls `Restrict`, whose v0.2.0 form is `landlock.Restrict(rules, TCPUnfenced)` and so behaves as before. No session-start code changed.

No change lacks a trace, so there is no unrequested-scope finding.

**Findings**

1. **MEDIUM · scope · `cmd/lym/tentermount.go:104-108` (`newTenterCommand`) and `cmd/lym/main.go:386-389`.** G2 is only partly built: lym's root persistent flags `-v`, `--envelope` and `--json` reach the tenter subtree, so `lym tenter <verb>` does not behave exactly as `tenter <verb>`.
   - Evidence: running both binaries.
     - `lym tenter run --json /bin/true` prints help and exits 0; `tenter run --json /bin/true` exits 125 with `unknown flag: --json`.
     - `lym tenter run -v /bin/true` and `lym tenter run --envelope /bin/true` accept the flag and go on to start the program. `tenter run -v /bin/true` exits 125 with `unknown shorthand flag: 'v'`.
   - `clihelp/jsonhelp.go:155-156` and `main.go:389` declare these flags on the root, so the mount inherits them.
   - The goal allows no lym behaviour except the exit-status mapping. The change description records accepting `--json`/`--help` as its own design decision, but no ruling records it, and it does not mention `-v` or `--envelope`.
   - `PATTERN-cli-cobra.md:78` ("with every verb and flag as tenter defines them") repeats the same inaccurate claim.

2. **LOW · scope · `cmd/lym/tentermount.go:124-126` (`runTenterMount`).** The exit mapping does not fully match "behaves exactly as `tenter`". For an error that is not a `*cli.ExitError`, tenter's own `main` prints `tenter: <err>` and exits 125 (`tenter@v0.2.0/cmd/tenter/main.go`). `runTenterMount` returns 125 and prints nothing. In practice the mount path barely reaches such an error, since flag errors already come back as `ExitError` through tenter's `SetFlagErrorFunc`. The code-correctness lens owns whether this is reachable.

No throwaway repositories created.

Tool calls:
1. `cat .../tenter/@v/v0.2.0.info` — to confirm v0.2.0 is commit `fef73e1` as G1 names; the inherited context held no module-origin record.
