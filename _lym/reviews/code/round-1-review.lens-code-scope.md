```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the Goal points of the decision record, and each Goal point to the changes that build it.

**Per decision (Goal points; the record has no `Added after Discussion` entries)**
- **G1 — tenter owns confinement; lym owns its whole list, the former defaults included; tenter is linked as a library, `cmd/tenter` is unused.** Built by C2 and C6. `/proc`, `/sys`, `/dev` and `/run` sit in `Ruleset`'s `systemReadDirs`. `dev-tty`, `git-config`, `git-config-dir`, `ssh-known-hosts`, `ssh-config` and `ssh-public-keys` sit in `grants.yaml`. Only `github.com/Knatte18/tenter/tenter` is imported.
- **G2 — add tenter at its tag, imported as `github.com/Knatte18/tenter/tenter`.** Built by C1.
- **G3 — wire the kept area parts to tenter with the full grant list at every start.** Built by C2 and C3.
- **G4 — lift the `CheckConfinement` refusal.** Built by C4.
- **G5 — move the grant list out of the area's reach: beside the area file, written only by `lym config area` from a host shell, read by start and the supervisor from there.** Built by C6. The commit message of 2e410cb29 records the "check first" step: only a write grant reaching a host input was refused.
- **G6 — restore the integration tests: deploy flow and record, Slack relay, cap-memory and kill-scope, host exits, attach scope; start from `newDeploySource` and `hostDeploy`.** Built by C8. Each flow has a subtest:
  - `DeployRunsTheOperatorsCommandFromItsOwnClone`
  - `TheRelayRunsOutsideTheAreaAsTheSupervisorsChild`
  - `TheCapVerbsSpareWhatRunsTheArea`
  - `HostExitsTakeNoCommandFromTheArea`
  - `AHostAttachRunsItsClientUnderTheArea`
- **G7 — docs left behind: the `overview.md` attach wording, the `area-contract.md` description, and a way forward that works from a `--hub-path` caller.** Built by C9 (`docs/overview.md` lines 111 and 177) and C4 (`CheckConfinement` removed; `noAreaFileWayForward` names where to run it).
- **G8 — pin v0.1.0, never read `tenter.Version`, write no network or env policy.** Built by C1. The diff reads no `tenter.Version` and writes no network or env section.

**Per change**
- **C1** `go.mod`, `go.sum`: traces to G2 and G8.
- **C2** `areaengine/ruleset.go`, `ruleset_test.go`: traces to G3 and G1.
- **C3** `launcher_linux.go`, `supervisor.go`, `supervisor_linux.go`, `protocol.go`, `attach_linux.go`, `areacli/attach.go` (restriction), `inside.go` (Rules in `SuperviseConfig`): traces to G3.
- **C4** `confinement.go` deleted, `start.go` kernel check, `guard.go` `hubServerWayForward`, `hubgeom/areaboot.go` refusals, `cmd/lym/areahubrefusal_integration_test.go`, `hubgeom/areaboot_linux_test.go`, `cli_test.go` `StartRefusesAKernelWithoutTheArea`: traces to G4 and G7.
- **C5** `show.go`:
  - the `kernel_refusal` field is forced by C4, since the old `confinement` field read `CheckConfinement`;
  - the `contract` field (`tenter.ContractOf`) and the rewritten Short and Long help trace to no Goal point (see the finding).
- **C6** `grantsfile.go`, `grants.yaml`, `config.go` (retired key), `template.yaml`, `configreg.go`, `configarea.go`, `configcli.go`, `hub.go` `grantsFile`, and `geometry.go`, `start.go`, `inside.go`, `show.go` reading `LoadGrants`, plus `grants_test.go`, `cli_test.go` `TheGrantListIsSetFromAHostShellOutsideTheHub`, `accountenv_test.go`: traces to G5.
- **C7** `file.go` `writeAtomically` extraction: forced by C6, since `WriteGrantsFile` shares the writer.
- **C8** `area_test.go`, `probe_linux_test.go`, `probe_other_test.go`, `testmain_test.go`: traces to G6.
- **C9** `docs/overview.md`, `docs/area-contract.md`, README, the `areaengine`, `areacli` and `hubgeom` `doc.go` files, PATTERN.md, `pattern/PATTERN-closed-area.md`, `pattern/PATTERN-config-layers.md`: traces to G7, and the rest is forced by C3, C4 and C6.
- **C10** help texts in `cli.go`, `attach.go`, `inside.go`, `start.go`: forced by C3 and C4.

No Goal point is left unbuilt.

**Findings**
1. Severity LOW, class `scope`, at `internal/areacli/show.go:79` (`"contract": tenter.ContractOf(areaengine.Ruleset(geom, file))`) and its Long help, lines 41–49 of diff piece 007.
   - `lym area show` gains a `contract` output field and help text that no Goal point asks for.
   - The entry asks to wire only "the area parts 662f724f2 kept". The 662f724f2 commit message says show's "rules and contract fields are gone", so this brings back a removed operator output.
   - The `kernel_refusal` field is forced by removing `CheckConfinement`; the contract is not.
   - Evidence: `.lym/burler/review-2336812254/diff/007-internal-areacli-part4.diff` lines 33–41 and 79; the 662f724f2 commit message ("its `--task` flag and its rules and contract fields are gone").
   - Fix: drop the `contract` field and its help text, or get a recorded parent ruling that keeps it. `TestArea`'s `APaneReachesOnlyTheGrantedSockets` and `cli_test.go` `ShowPrintsTheGrantsAndTheirContract` assert on it and would change with it.

Tool calls: none. Throwaway repositories created: none.
