```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which maps each change in the diff to the Goal it builds.

**Decisions** (the record has a Goal and no `Added after Discussion` entries):
- **G1**: stop every shell command of a tented session from printing `~/.bashrc: Permission denied`. The board entry suggests granting a read of the rc files or starting the tented shell without them.
- **G1's source**: the entry cites `docs/research/area-trial-lyt-steps-4-7.md`. Acting on that study forces an update to its preamble and index entry under PATTERN-research-preamble.

**Changes and what each traces to:**
- **C1** traces to G1. `internal/tenting/shelllevel.go` (new) and `forAgent` setting `Env: innerShellEnv()` (`internal/tenting/tenting.go:473`) give every program inside tenter `SHLVL=1`. A bash on a socket then no longer takes itself for the outermost shell, so it skips `~/.bashrc`. That is the "start the tented shell without them" idea. The package-doc line and `ForAgent` doc line in `tenting.go` describe C1 and are forced by it.
- **C2** is forced by C1. `tentConfinement` (`internal/shuttleengine/tentaccount.go:242`) now adds its variables to `confinement.Env` instead of replacing it, and its doc comment changes with it. Without this, C1's variable would be dropped for agent sessions and code runs.
- **C3** is forced by C1. `operatorLaunchInTenter` (`internal/claudecli/machine.go:382`) now uses `maps.Copy` into `confinement.Env`. This is the same replace-to-merge change for the operator's own tented session.
- **C4** traces to G1 and is forced by C1. The new `TestAgentPolicy_ABashOnASocketReadsNoStartupFileOfTheUser` and the file-header line in `internal/tenting/agentpolicy_hub_linux_test.go` are G1's regression proof. The updated expectations in `internal/claudecli/machine_test.go` and `internal/shuttleengine/tenter_test.go` (`tentVars`, `codeRunVars`, the `TestCodeRunConfinement` env map) are forced by C1–C3 changing the start line.
- **C5** is forced by C1. The line in `docs/overview.md` and the line in `internal/shuttleengine/doc.go` describe the new variable a tented start carries.
- **C6** traces to G1's source and is forced by PATTERN-research-preamble. Both the outcome line in the `docs/research/area-trial-lyt-steps-4-7.md` preamble and the matching line in its `docs/research/README.md` index entry record the acted-on finding.

**Decisions and the changes that build them:**
- G1 is built by C1, with C2 and C3 needed for it to reach every start path, and proved by C4.
- G1's source is updated by C6.
- No `Added after Discussion` entries exist.

**Findings:** none.
- Every hunk traces to G1 or is an edit G1's change forces, so the diff has no unrequested scope.
- G1 is built.
- Taking the "start without the rc files" route over a grant needs no `Pattern-Departure:` trailer: the board entry offers both ideas, and no PATTERN entry forbids either.
- `SHLVL=1` also reaches code runs and the harden deploy. That comes from their sharing `ForAgent`, and is not a separate change.

Tool calls: none. No throwaway repositories were created.
