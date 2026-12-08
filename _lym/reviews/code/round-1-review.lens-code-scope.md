```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a goal point or added decision of the record (code-scope lens).

**Decisions**
- G1: remove every part that builds or applies a Landlock or seccomp restriction, with its tests (kernel check, ABI probe, ruleset and rights, Restrict and its filter, session narrowing with its verb, contract, the areacli callers, and the probe and survey tests).
- G2: keep lym's parts (area file, grants, geometry, supervisor and its scopes and exits, deploy, Slack relay, reed view, Claude's state home). A kept part that only fed the ruleset stays as data with no consumer.
- G3: `lym area start` and a hub start with `area.enabled` on refuse until lym calls tenter, naming why.
- G4: `lym area show` and `docs/area-contract.md` say the same, and the docs drop the Landlock specifics.
- A1 (added after Discussion): keep the symlink-free open family. Remove the machinecost probe and its ABI field, the launcher's and attach client's self-restriction, and the rules verb. Keep the inside test, CapAdmission, the attach-scope check and CheckLegacyTIOCSTI. PathGrant's mask becomes access names.

**Changes → decision**
- C1, removals in areaengine: `restrict_*`, `ruleset.go` minus the start checks, `contract.go`, `session.go` and its test, `CheckKernel`/`LandlockABI`, `HubRulesFromInside`, `VerbRules`, `Answer.Rules`, `SuperviseConfig.Rules`, `logRuleset`. Traces to G1 and A1.
- C2, the launcher and attach client no longer restrict themselves, and the protocol's first message is now the hub root (`launcher_linux.go`, `attach.go`, `supervisor_linux.go`, `protocol.go`, `attach_linux.go`). Traces to A1.
- C3, `grants.go` uses access names; `geometry.go` clones them; the `AreaWriteDirs` check changed. Traces to A1.
- C4, `ruleset.go` renamed to `startchecks.go`, keeping Geometry, CheckWrites and the marketplace checks; tests moved to `startchecks_test.go`. Traces to G2, forced by C1.
- C5, `confinement.go` (CheckConfinement), `start.go`, and the four refusals in `hubgeom/areaboot.go` with their test and doc. Traces to G3.
- C6, `show.go`: prints path grants and the confinement; drops the ABI, rules, contract and `--task`. Traces to G4. Dropping `--task` is forced by removing the session contract.
- C7, `docs/area-contract.md`. Traces to G4; one part does not (finding 1).
- C8, `overview.md`, README, glossary, PATTERN.md and `pattern/PATTERN-closed-area.md`, areacli/areaengine/hubgeom `doc.go`, `cli.go` Long text. Forced by C1, C5 and C6.
- C9, `shuttleengine` drops `areasession.go`, its callers' wrapping and its doc section. Traces to G1 (session narrowing).
- C10, `areacli/session.go` and the session verb, `measure.go` (RestrictionToMeasure), `export_test` RunSession and its cli_test rows. Traces to G1 and A1.
- C11, machinecost loses `landlock.go`, the `-landlock` flag, the config fields, the Machine ABI field, the render lines and its test rows. Traces to A1.
- C12, deleted tests `area_test.go`, `area_llm_test.go`, `survey_linux_test.go`, `probe_*_test.go` and the testmain probe hook. Traces to G1; each needed a Landlock domain and gated on CheckKernel.
- C13, `SessionNarrowedEnv` moves from areaengine to hubgeom, with the tendercli and hubgeom test updates. Traces to G2 (stays as data with no consumer), forced by deleting `session.go`.
- C14, a local `eventually` helper in `hostexits_test.go`. Forced by deleting `area_test.go`.
- C15, the allow lists in `cmd/lym/hermeticenv_test.go` and `sandbox_coverage_test.go`. Forced by C1.
- C16, the research README and survey study relink the deleted walk test. Forced by C12.
- C17, `kernel_test.go` reduced to TestCheckLegacyTIOCSTI. Traces to G1 and A1.
- C18, commit 9de7b66 (gofmt of the Env field). Forced by C1 removing the `Rules` line.

**Decision → changes**
- G1: C1, C9, C10, C12, C17
- G2: C4, C13, plus the code left untouched
- G3: C5
- G4: C6, C7, C8
- A1: C1, C2, C3, C10, C11; the open family is untouched

Every decision is built.

**Findings**

1. LOW · scope · `docs/area-contract.md:123-148` (diff 003-docs.diff lines 125-148). The diff deletes the whole `### First boot` section of the contract doc. That section covers the empty area Claude folders, lym marking first-run setup done, the refused launch on an account with no login, and the operator's four-step `lym claude login` way forward. This is Claude's per-hub state home and the launch's login refusal, which G2 keeps and which stay in code (`internal/shuttleengine/claudeengine/startup.go` and `accountrow.go` hold the login and first-run handling). It is not a Landlock specific that G4 lets the docs drop. The only Landlock-dependent clause is "since no grant reaches the logins in the user's own Claude folders". Fix: restore the section and drop or reword that one clause.

2. LOW · scope · `docs/area-contract.md` (diff 003-docs.diff lines 73 and 110). The diff deletes two statements about kept behaviour that are not Landlock specifics:
   - "In an area that sets no `LYM_STATE_HOME` … the launch leaves `XDG_STATE_HOME` alone." The behaviour stays in code: `internal/shuttleengine/claudeengine/doc.go:249`.
   - "Any other `LYM_` variable, `LYM_REED_TMUX_CONF` among them, reaches the area only through an `env_keep` grant the hub adds." The env_keep grant is kept, `areaengine/grants.go`.
   
   G4 licenses dropping only the Landlock specifics. Fix: restore both sentences.

Tool calls:
1. Grepped `internal` for the first-run and login handling and the `LYM_STATE_HOME` launch rule. My context did not show whether the behaviour behind the deleted doc sections still exists in code.

No throwaway repositories were created.
