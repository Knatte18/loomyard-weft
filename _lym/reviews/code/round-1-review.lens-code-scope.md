```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions that ask for them (code-scope lens).

**Per change**

- **C1. Remove the `lym tenter` mount.** Hunks: `cmd/lym/main.go`, the deleted `cmd/lym/tentermount.go` and its test, the skip in `cmd/lym/clitree_test.go`, the exclusion in `cmd/lym/sandbox_coverage_test.go`, the mount lines and module entry in `docs/overview.md`, and the section in `pattern/PATTERN-cli-cobra.md`. Traces to Goal point 1.
- **C2. The `shuttle.tenting` key.** Hunks: `internal/shuttleengine/config.go` (field and `CategoryNone`), `template.yaml`, `config_test.go`. Traces to entry B.
- **C3. The `internal/tenting` package.** Hunks: `Look`, `Confinement.Line`, `Confinement.Argv`, its tests, and the `docs/overview.md` tree line. Forced by C4, C5 and C6, as the code those three share.
- **C4. Shuttle sessions under tenter.** Hunks: `internal/shuttleengine/tenter.go` (`launchWithTenter`, `lineInTenter`); the wiring in `run.go:launch`, `relaunch.go`, `accountrelaunch.go` and `open.go` (code and doc comment); `fixture_test.go` (`withTenter`); `tenter_test.go`; `doc.go`; the `docs/overview.md` shuttle paragraph. Traces to Goal points 2 and 3, entry A (every LLM, the orch and webster included) and entry B (follows the switch).
- **C5. Gate shells under tenter.** Hunks: `internal/gatecli/tenting.go` (`gateConfinement`), the `testRequest` confinement fields, the resolve points in `run.go` and `redfirst.go`, the passes in `build.go`, `redfirstcheckout.go` and `tierrun.go`; the confinement parameter of `gaterun.NewShellChild` on Unix and Windows and the `Command.Confinement` field; `lymdirs.TenterGateConfigDirName`; `gatecli/doc.go`; the `docs/overview.md` gate paragraph. Traces to entry C points 1–3, entry A (gate test runs) and entry B.
- **C6. The operator's own session.** Hunks: `internal/claudecli/machine.go` (`operatorLaunchInTenter`, `warnOperatorUnconfined`), `claudecli/doc.go` and the `docs/overview.md` `lym claude` line. Commit `1bdf632` adds the guard for a nil location. Traces to entry C point 5 and entry B.
- **C7. The lost process tag in the docs.** Hunk: the `gaterun/doc.go` paragraph on the `LYM_GATE_CHILD_` tag under tenter. Traces to entry C point 4; the change description records it under `## Open risks`.
- **C8. Two lines dropped from the `Runner` doc comment** (`internal/shuttleengine/run.go:29-30`): "Runner is told its anchor path, worktree root, and pane cwd as plain strings and derives none of them; populating all three with usable absolute paths is the caller's obligation." Traces to no decision, and no traced change forces it.

**Per decision**

- **Goal point 1** (remove the mount and its PATTERN section): built by C1.
- **Goal point 2** (look tenter up on PATH and start each agent session through it, the worktree as its area): built by C4, with C3.
- **Goal point 3** (no tenter on PATH, start as today): built by C4 and C3 (`Look` returns "", and the launch is returned unchanged).
- **Goal "only agents run inside tenter"**: superseded by entry A, so nothing is owed.
- **Entry A, "Every LLM and every gate test run under tenter"**:
  - Every LLM session: built by C4 and C6. Every Runner path (launch, both relaunches, Open) is wrapped. The other exec sites I found are not LLM launches: the status and runs strands start lym, `hardenwiring` starts `lym gate test`, and the farm is out of scope.
  - Gate test runs: built by C5.
  - "in a confinement with no network": built by no change (finding 1).
- **Entry B, "A tenting switch chooses tenter, not PATH"**: built by C2, C4, C5 and C6.
- **Entry C, "The gate under tenter"**:
  - Point 1 (config dir as one constant in the Bolt checkout): C5.
  - Point 2 (missing dir warns once per call, lym never writes it): C5.
  - Point 3 (every local tier command and build step, in gate test and the red-first checkout; farm unwrapped): C5.
  - Point 4 (record the lost tag in the change description): C7 plus `_lym/landing/summary.md`'s `## Open risks`.
  - Point 5 (operator session from `lym claude`): C6.

**Findings**

1. **MEDIUM · scope** · `internal/gatecli/tenting.go:54` (`gateConfinement`) and `internal/gatecli/doc.go:11-18`
   - Summary: entry A says a gate's test run "runs in a confinement with no network", and no change in the diff makes or states that.
   - Evidence: `gateConfinement` only checks that `_tenter-gate/` exists as a directory. It sets `TENTER_CONFIG_DIR` and never reads or requires the policy's `network` section. tenter's README (`network` section) shows the policy may still grant `access: proxy`, so with the wrong policy a gate run reaches the network.
   - The `# Confinement` section of `gatecli/doc.go`, the template comment (`template.yaml:15`) and the `docs/overview.md` gate paragraph never say the gate's policy must deny network. The change description only says the policy is "where its network setting lives".
   - Fix: at least state in `gatecli/doc.go` and the template comment that `_tenter-gate/grants.yaml` must allow no network. Better, have `gateConfinement` refuse or warn when that policy allows network access.

2. **LOW · scope** · `internal/shuttleengine/run.go:29-30`
   - Summary: the diff deletes two lines of the `Runner` doc comment, the caller's duty to supply absolute paths, and no decision asks for that.
   - Evidence: the base text, from `git show 5d260dfc8:internal/shuttleengine/run.go` lines 28–29, against the removal in diff piece 007.
   - Fix: restore the two lines.

Tool calls:
1. Grep across `internal` and `cmd` for exec of claude, codex or other binaries outside the shuttle Runner, plus the base `Runner` doc comment. Needed to check that entry A's "every LLM session" has no other launch site, and to see the deleted lines in full; the context held only the `NewRunner` and `AddStrand` sites and the diff hunk.
2. `internal/loomcli/hardenwiring.go:280-310`. Needed to tell whether that exec site starts an LLM; it is a `lym gate test` call, which the gate wrap covers.

No throwaway repositories were created.
