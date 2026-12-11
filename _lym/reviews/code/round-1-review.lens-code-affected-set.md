```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set lens: what the diff's changed signatures and behaviours force outside the changed lines.

**Per change: the set found, covered or not**

1. **`tenting.ForAgent` and `forAgent` gain `accountDir`; `ForAgentUnder` in `export_test.go`.**
   - Callers: `shuttleengine.AgentConfinement` (`tenter.go:94`) and `TestForAgent` (`tenting_test.go:394-432`).
   - Docs: the `tenting.go` file header.
   - All covered.
2. **`shuttleengine.AgentConfinement` gains `accountDir`.**
   - Callers: `tentConfinement` (`tentaccount.go:123`) and `claudecli/machine.go:349`.
   - All covered.
3. **`CodeRunConfinement` gains `anchorPath` and `accounts`.**
   - Callers: `hubgeom/coderun.go:20` and `gatecli/tenting.go:46`.
   - `CodeRunConfiner` reaches the hardencli, driftcli, loomcli, webstercli and webstergeom sites and needs no edit.
   - All covered.
4. **`codeRunConfinement`, `revivalLine`, `checkTenterStart`, `checkSessionStart` and `launchWithTenter` change their parameters.**
   - Callers: `open.go:148`, `relaunch.go:68`, `tenter.go` (several sites), `tentingrestart.go:79,165`, and `tenter_test.go:294-563`.
   - All covered.
5. **`RevivalWrap` gains `accounts` and returns `func(strandGUID, line)`; `SetRevival`'s rewrite takes the strand guid.**
   - Callers: `areacli/inside.go:273`, `battencli/wire.go:1376`, `reedcli/cli.go:137` and `reedengine/lock.go:89`.
   - Tests: `lock_test.go`, `strand_integration_test.go` and `strandops_integration_test.go`.
   - Docs: `reedengine/doc.go:119`, updated; `shuttleengine/doc.go:109`, which the new account paragraph at `:118` complements.
   - All covered.
6. **`OperatorLaunch` gains `AccountDir` and `TentEnv`.**
   - Producer: claudeengine `OperatorLaunch`. Consumer: claudecli `operatorLaunchInTenter`.
   - `claudecli/doc.go:41-48` says only that this machine's paths fill the declared placeholders.
   - Covered loosely: the account directory counts as a machine path.
7. **`Confinement.Env` and the changed `Argv` merge order (a caller's env entry now overrides `c.Env`).**
   - Other `Argv` callers are `hardencli/cli.go:76` and `tenting.go:811`; both pass nil env, so nothing changes for them.
   - Other `LineWithEnv` callers (`driftengine/steprun.go:145`, `cardverify/runner.go:106`, `gaterun/child_unix.go:40`, `languageconfig/renamecheck.go:70`) pass env lists of gate- or step-set names only.
   - Covered.
8. **`Unwrap` reads past the `'-u' 'NAME'` words.** Covered by a new row in `TestUnwrap`.
9. **New `hubgeom.TentAccounts`.** `hubgeom/doc.go` and the `coderun.go` header are updated; hubgeom already imports `shuttleengines` (`listedaccount.go`, `accountletters.go`). Covered.
10. **New `tenting.PlaceholderAccountDir` / `account_dir`.**
    - The placeholder list in `shuttleengine/doc.go:53-59` is not updated (finding 1).
    - No template, stencil, spec or `docs/` file lists placeholders: a search for `creel_dir` and `lym_temp` in md, yaml and tmpl files found none.
11. **Declared PATTERN changes:** none are declared, and the diff touches no `PATTERN.md` or `pattern/` file. Nothing to raise.
12. **Commit messages and departures:** no `Pattern-Departure:` trailer. None is needed: no PATTERN entry is departed from, so the rubric's trailer bullet raises nothing.

**Findings**

1. **LOW · consistency** — `internal/shuttleengine/doc.go:53-59`.
   - The package doc's list of the placeholders lym passes by `--set` ("for the placeholders the policy declares alone: `worktree`, `records` … and `tmpdir`") does not name `account_dir`.
   - The list reads as complete. The account placeholder is described only in a separate paragraph at `:118`.
   - Evidence: `internal/shuttleengine/doc.go:54-59` and `:118`.
2. **LOW · design** — `internal/tenting/tenting.go:486` (`declaredAccountDir`).
   - The engine-neutral tenting package's refusal names a Claude-only verb, `` `lym claude run` ``, as its way forward.
   - That hard-codes one engine where `PATTERN-code-conventions` ("no caller names an engine") wants the engine reached through the provider seam.
   - On a hub whose engine is Codex, the way forward points at a verb for the wrong engine.
   - Evidence: `tenting.go:486`; `pattern/PATTERN-code-conventions.md`, under No hard-coded choice → Engine.
3. **LOW · consistency** — `internal/shuttleengine/claudeengine/tentaccount.go:1250` (`NextTentAccount`).
   - The refusal spells the verb as the literal `lym claude account register <n>` instead of using the package's `accountRegisterCommand` constant (`accountregistry.go:39`).
   - `LaunchedTentAccount` at `:1217` of the diff piece uses the constant, so the verb name is now one more repeated literal.
   - `PATTERN-code-conventions` asks for one named constant for a name that can go stale. The literal already appears at `accountenv.go:254`.
   - Evidence: `tentaccount.go` NextTentAccount; `accountregistry.go:39`.

**Tool calls**
- grep for callers of every changed signature: the manifest held definitions, not the full caller set.
- grep for docs, tests and package docs naming `account_dir`, revival and placeholders: to find doc members of the set the manifest did not read.
- read of the `shuttleengine/doc.go` and `claudecli/doc.go` spans, the `tenting` file list and hubgeom's `shuttleengines` imports: to check doc coverage and the import set.
- grep of md and yaml templates for placeholder lists, and of non-engine packages naming Claude verbs: to find stencils or templates that list placeholders, and engine names in neutral packages.

I created no throwaway repository.
