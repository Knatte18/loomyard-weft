```yaml
lens: code-scope
outcome: reported
```

I traced the diff against each Goal point of the decision record (code-scope lens). Every Goal point is built, and every change traces to one or is forced by one. **No scope findings.**

**Decisions.** The record has no `Added after Discussion` entries, and its `## Decisions` section is empty. The decisions are the points under `## Goal`:

- **G1:** every local gate tier command and the build step run under tenter with the hub's one `_tenter/`. `_tenter-gate/` goes away, and the llm tier gets the network `_tenter/` grants.
- **G2:** a raw plan card Verify line that is not a single gate call (`cardverify/runner.go`, `verifyrun/run.go`).
- **G3:** Drift's capture and compare (`driftengine/steprun.go`).
- **G4:** the hardener's dev deploy.
- **G5:** the language rename checks.
- **G6:** all of these follow `shuttle.tenting`. With it on and tenter missing or refusing, the step fails with the session launch's way forward and never runs unconfined.
- **G7:** farm runs stay out.

**Per change, the decision it traces to:**

- **C1:** `shuttleengine.CodeRunConfinement` and `codeRunConfinement`, plus `checkStart` shared with the session launch (`internal/shuttleengine/tenter.go`) → G6. The session launch moving onto `checkStart` traces to G6's "same way forward"; its fallback wording "check the session's tenter start" becomes "check the tenter start". The `shuttleengine/doc.go`, `template.yaml` and `tenter_test.go` changes are forced by C1.
- **C2:** `hubgeom.CodeRunConfiner` (`hubgeom/coderun.go`, `hubgeom/doc.go`) → a helper forced by the G2–G5 wirings.
- **C3:** the gate confinement goes through the resolver and refuses instead of warning (`gatecli/tenting.go`, `run.go`, `redfirst.go`, `cli.go`, `doc.go`) → G1, G6. Removing `lymdirs.TenterGateConfigDirName` (`lymdirs/dirs.go`) → G1.
- **C4:** `cardverify.Runner.Confine` (`cardverify/runner.go`, `doc.go`, `runner_test.go`), the `lym gate card-verify` wiring (`gatecli/cardverify.go:133-138`) and the record-batch re-run (`websterengine/geometry.go`, `recordbatch.go:583`, `hubgeom/webstergeom.go`) → G2. The `loomcli/wiring_test.go` edit is forced by the new func field; its `Loosened-Check:` trailer is on commit 53bae72.
- **C5:** the drift `Confine` field (`driftengine/capture.go`, `compare.go`, `steprun.go`, `doc.go`, `compare_test.go`) and both wirings (`driftcli/wiring.go`, `loomcli/driftwiring.go`) → G3.
- **C6:** the hardener deploy goes through `Confinement.Argv` (`hardencli/cli.go`, `doc.go`, `cli_integration_test.go`) → G4.
- **C7:** `RenameCheckRunnerWithEnv` takes a confine reader (`languageconfig/renamecheck.go`, `doc.go`, `renamecheck_run_test.go`), and both wirings pass it (`webstercli/wiring.go:252`, `loomcli/wiring.go:904`) → G5.
- **C8:** `docs/overview.md`, plus the study's preamble and index entry (`docs/research/llm-code-run-unconfined.md`, `README.md`) → forced by C1–C7. PATTERN-research-preamble requires these whenever a change acts on a study.

**Per decision, the changes that build it:**

| Decision | Changes |
| --- | --- |
| G1 | C3, C8 |
| G2 | C4, C2 |
| G3 | C5, C2 |
| G4 | C6, C2 |
| G5 | C7, C2 |
| G6 | C1, C3–C7 |
| G7 | No change: `NewShellChild` and the build step wrap only local runs, and the farm path is untouched |

**Is G2 complete?** The Goal names `verifyrun/run.go`, which the diff does not touch. That is not a gap:
- The wrap happens in `cardverify` before `verifyrun.Run` is called (`cardverify/runner.go:104-117`).
- The study's path 3 is the same pair of sites (`docs/research/llm-code-run-unconfined.md:69,135-136`).
- The other `verifyrun.Run` callers are outside the Goal. `verifytree/verify.go:570,596` starts a child `lym gate test`, which confines its own tiers (study path 1, lines 95-98). `battencli/land.go:244,272` is study path 7, which the Goal does not name.

**Findings:** none.

**Outside this lens:** `resolveConfinement` sits before the local-or-farm choice (`gatecli/run.go:126` against `:224`). A farm-only call with the switch on and no tenter is therefore refused, which the handler or code-correctness should judge against G7.

**Throwaway repositories created:** none.

**Tool calls:**
1. Grep for `verifyrun.Run`/`RunTied` callers and gate `exec.Command`/`NewShellChild` sites — to find Verify-line or tier spawn sites beyond the diff that the manifest did not list.
2. Read `verifytree/verify.go:530-600` and the study's headings — to judge whether that `verifyrun.Run` caller is a G2 gap, and to map the study's path numbers to sites.
3. Read study path 1 (lines 85-110) and `verifytree/verify.go:495-525` — to confirm `verifytree` runs a child gate call, which G1 covers, and not a raw Verify line.
