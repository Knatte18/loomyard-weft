```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

**Decisions**, the goal points under `## Goal` of `_lym/discussion/decision-record.md`. The record has no `Added after Discussion` entries.
- **G1**: build tenter into the lym binary, used around agent launch, as `lym tenter run <agent> ...`.
- **G2**: the rest of lym never runs inside tenter.
- **G3**: dispatch `tenter run` before cobra parses lym's root flags.
- **G4**: lym's package initialisers run in the wrapper before the restriction, and a test checks that no open file or environment variable of lym's reaches the agent.
- **G5**: one binary, so no separate install and no version match between lym and tenter.

**Per change, what it traces to**
- **C1** (`cmd/lym/main.go`): the early dispatch in `main` and `runTenter`, with tenter's command mounted under a `lym` parent. Builds G1, G2 and G3.
- **C2** (`cmd/lym/main_test.go`): `TestRunTenter_MountsTenterUnderLymsName`. Forced by C1, as its test.
- **C3** (`cmd/lym/tenterwrapper_test.go`, `cmd/lym/testmain_test.go`): the leak check and TestMain's report branch. Builds G4.
- **C4** (`internal/tenting/tenting.go`):
  - `Look` now finds the running lym binary through `selfexec.LymBinary`, with a stub on PATH under go test.
  - `Line`, `LineWithEnv`, `runArgs` and `Argv` render `<lym> tenter run`.
  - `HostCommand` is new; `notEnforcedPrefix`, `ApproveLine` and `Absence` change to match.
  - `Unwrap` reads both the old and the new shape.

  Builds G1 and G5. The Unwrap change and the prefix change are forced by C1's new command path and line shape.
- **C5** (tests in `internal/tenting`, `internal/shuttleengine` and `internal/cardverify`): new expected shapes and prefix. Forced by C4.
- **C6** (`internal/shuttleengine`: `tenter.go` messages, `config.go`, `doc.go`, `fixture_test.go` comments): way-forward text and docs. Forced by C4, since the old text went stale.
- **C7** (`docs/overview.md`, `internal/claudecli/doc.go`, `internal/gaterun/doc.go`, `pattern/PATTERN-cli-cobra.md`): docs and rule background describing `lym tenter`. Forced by C1 and C4.
- **C8** (`go.mod`, `go.sum`, `internal/areacli/show.go`): the tenter upgrade to pseudo-version `0ef5f7e`, plus `ContractOf`'s new nil argument. Forced by G1: the change description says v0.2.0's `cli` package lacks the `approve` verb lym's messages name. The `areacli` edit is forced by the upgrade's signature change.

No change traces to nothing, and no `Pattern-Departure:` trailer is needed.

**Per decision, what builds it**
- G1: C1, C4, C8.
- G2: C1. The dispatch runs before `newRoot`, so none of the root's hooks, flags or exit steps run.
- G3: C1.
- G4: C3.
- G5: C4 (`Look` uses the running binary) and C8 (the dependency pin).

Every decision is built by at least one change.

**Findings**

None in this lens. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

The goal's "used only around agent launch" does not make the gate, card-verify, drift, harden and rename-check code runs unrequested scope. Those already ran under tenter before this diff, and the diff only re-points them from the standalone program to the `lym tenter` verb. This follows from C4, not from new scope.

Outside this lens, for the affected-set lens and the handler: stale "standalone program / PATH" wording remains at `internal/shuttleengine/template.yaml:15` and `internal/shuttleengine/doc.go:101`.

Tool calls: none. I created no throwaway repository.
