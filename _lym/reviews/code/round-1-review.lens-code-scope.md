```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the Goal points of the decision record, which is the answer key here; the record has no `Added after Discussion` entries.

**Goal points (from the board entry's `## Goal`)**
- G1: `--set account_dir=<dir>` at every session launch, relaunch, tenting-switch restart, `lym claude run`, `lym claude login`, revival and code run whose policy declares it. The Goal's "Takes" names the mechanism: a code run reaches its session's run record "through the strand's GUID and `FindRun`".
- G2: refusals for an unregistered account and for no account to name.
- G3: `CLAUDE_CONFIG_DIR` set or unset by name on a tented code run's env list.
- G4: `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` on every tented Claude line and tented code run.
- E1: exports `tenting.PlaceholderAccountDir`, called by `AgentConfinement` and claudecli's operator launch.
- E2: exports a claudeengine accessor of the launched account, called by shuttleengine's revival and code-run paths.
- E3: the revival hook gains a strand GUID argument, passed by reedengine's `revivalCmd`.

**Per change**
- tenting `PlaceholderAccountDir`, `ForAgent`/`forAgent` account resolver, `declaredAccountDir`, `ForAgentUnder` and the `TestForAgent` rows → G1, G2, E1.
- tenting `Confinement.Env`, `LineWithEnv`/`Argv` rendering, `unsetFlag`, `Unwrap` doc and the Line/Argv/Unwrap test rows → G3, G4. The `unsetFlag` constant replacing the `"-u"` literal is forced by its new second use.
- shuttleengine `tentaccount.go` (`TentAccount`, `TentAccountReader`, the resolvers, `tentConfinement`) → G1, G2, G3, G4; it carries E2 through an interface (see below).
- shuttleengine `rundir.go` `findRunningRunByStrandName` → G1 code run, but it departs from the mechanism the Goal names (finding 1).
- shuttleengine `tenter.go` (`CodeRunConfinement`, `AgentConfinement`, `RevivalWrap`, `revivalLine`, `launchWithTenter`, `checkSessionStart`, `checkTenterStart`), `open.go`, `relaunch.go` → G1 for launch, relaunch, revival and code run.
- shuttleengine `tentingrestart.go` → G1 tenting-switch restart.
- shuttleengine `accountkeeper.go` `OperatorLaunch.AccountDir`/`TentEnv`, claudeengine `OperatorLaunch`, claudecli `operatorLaunchInTenter` → G1 run and login (both reach it, `machine.go:175` and `:205`), G4, E1.
- claudeengine `tentaccount.go` (`TentEnv`, `LaunchedTentAccount`, `NextTentAccount`, `numberedTentAccount`, `defaultTentAccount`) and its test → G1, G2, G3, G4, E2.
- reedengine `SetRevival` signature and `revivalCmd` passing `strand.GUID` → E3. Its tests are forced edits.
- reedcli, battencli and areacli passing `hubgeom.TentAccounts` → forced callers of the new `RevivalWrap` parameter (G1 revival).
- hubgeom `TentAccounts` and `CodeRunConfiner` → forced wiring of the reader (G1 code run and revival); hubgeom is in the record's Scope list.
- gatecli `codeRunConfinement` → G1 code run.
- doc.go edits in shuttleengine, claudeengine, hubgeom and reedengine → forced by the traced changes.
- shuttleengine `TestTentAccount` and edits to the existing tests → the acceptance criteria and forced signature updates.
- Unrequested changes: none.

**Per Goal point**
- G1 and G2: built by the changes above.
- G3: built through `Confinement.Env`. It is set by value, `CLAUDE_CONFIG_DIR=<dir>` or `env -u CLAUDE_CONFIG_DIR`, which still names the variable explicitly, so I read it as meeting "by name". The summary records the choice.
- G4: built by claudeengine `TentEnv`, merged in `tentConfinement` and `OperatorLaunch`.
- E1: built.
- E2: built as exported methods of `*Claude` behind `shuttleengine.TentAccountReader`. shuttleengine reaches them through `hubgeom.TentAccounts`, not a direct call. The summary explains the import cycle; the accessor exists and the caller paths are the ones the Goal names. No finding.
- E3: built.

**Findings**

1. MEDIUM, scope.
   - Location: `internal/shuttleengine/tenter.go:62` with `internal/shuttleengine/rundir.go:373-410` (`findRunningRunByStrandName`).
   - Summary: the Goal says a code run "reaches its session's run record through the strand's GUID and `FindRun` (rundir.go)". The diff instead matches the inherited `LYM_STRAND_NAME` against `RunState.StrandName` among running records, newest `CreatedAt` first, and never resolves a GUID or calls `FindRun`.
   - Only the change description records this (`summary.md:55-57`). No commit trailer records it, and the record has no `Added after Discussion` entry or ruling that settles it.
   - Evidence: decision record Goal, "so the code run reaches its session's run record through the strand's GUID and `FindRun` (rundir.go)"; `tenter.go` diff hunk, `codeRunTentAccount(accounts, runDirRoot(cfg, anchorPath), os.Getenv(agentname.StrandNameEnv))`; commit 3f564a0's message, which says "a code run that of its session's running run" and names no departure.
   - Fix: resolve the strand name to its GUID and look the run up through `FindRun` as the Goal names. If the name lookup stays, defer to the run's parent for a ruling on the departure.

Tool calls:
1. grep of `runOperatorSession(` callers in claudecli and of `Added after Discussion` in the record — the context showed only the `run` verb's caller, not `login`'s, and whether the record carries amendments.

I created no throwaway repositories.
