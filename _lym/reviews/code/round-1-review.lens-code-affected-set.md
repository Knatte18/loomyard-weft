```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced everything outside the changed lines that the diff's changes force to change.

**What each change reaches, and whether the diff covers it**

1. **New field `TriageAgentDeps.LineUndelivered`** (`internal/dobbyengine/triageagent.go:50-52`).
   - Places that build `TriageAgentDeps`: `internal/beamcli/dobbyagents.go:39` (wired), `internal/dobbyengine/triageagent_test.go:85` (wired), and `internal/dobbyengine/intake_test.go:178` (left nil). A nil value restarts no agent, so that test is unaffected. Covered.
2. **New restart path in `concludeTriageAgent` / `restartUndeliveredTriageAgent`**, a new way the agent ends before its deadline.
   - The package doc's triage-agent section, `internal/dobbyengine/doc.go:926-954`, is not covered: see F1.
   - The function doc of `concludeTriageAgent` is updated. Covered.
   - The file header of `triageagent.go` is updated. Covered.
   - The `triageagent_test.go` header is updated. Covered.
   - `docs/overview.md:332` describes the triage agent only in general terms, so it stays accurate. Covered.
   - Nothing under `pattern/` or `PATTERN.md` names triage-agent conclusion. Nothing to update.
3. **New method `Runner.PromptTaken`** (`internal/shuttleengine/startprompt.go`).
   - Its only caller is `runnerAgentShuttle.LineUndelivered`.
   - Both the `shuttleengine/doc.go` line and the `startprompt.go` file header are added. Covered.
   - It reuses `FindRun`, `engineFor` and `promptTurnStartedSince` without changing their signatures. Nothing else is affected.
   - The method is reachable from a `main` package through beamcli, so `PATTERN-test-only-code` is satisfied.
   - It holds no engine-specific code; it gates on the `SessionSignalParser` interface. `PATTERN-shuttle-provider-seam` and `PATTERN-code-conventions` (no hard-coded engine) are satisfied.
4. **New method `runnerAgentShuttle.LineUndelivered`** (`internal/beamcli/dobbyagents.go:43`).
   - It builds its runner through `battencli.ShuttleRunner`. That calls `primeShuttleRunner` (`internal/battencli/cancelcmd.go:622`), which is the same `primeAccess` plus pause-geometry path that `TriageShuttle` uses to start the agent. The run directory root and anchor therefore match the run being probed. Covered.
   - The beamcli `doc.go` line is added and accurate: it reads the run record and events through `PromptTaken`, and the pane through `SessionIdle`. Covered.
5. **New daemon fields** (`internal/dobbyengine/loop.go`). They are in memory only and no record format changes, so nothing reads them outside `restartUndeliveredTriageAgent`. Covered.
6. **Commit messages.**
   - `eb61f11` carries a `Root-Cause:` trailer naming the defect: nothing retypes the dropped prompt after the start verb exits, and the dobby never checks for it.
   - `063ca64` carries no departure or loosened-check trailer and needs none, since it removes only prose its own commit had added.
   - Neither commit carries a `Pattern-Departure:` trailer. Covered.
7. **Declared PATTERN changes.** The directive declares none, and the diff edits no `PATTERN.md`. Nothing to land.
8. **Stencil wording.** The diff changes no stencil. Not applicable.

**Findings**

- **F1 — LOW, consistency** — `internal/dobbyengine/doc.go:936-937` (and `:951-952`)
  - Summary: the package doc's triage-agent section still says the dobby ends the agent only once its report reads or its deadline passes. It says nothing about the new restart of an agent whose line never reached its idle session. The record removal on restart, which leaves the notes unmarked and sets the owed flag, is also missing.
  - Evidence:
    - `git show 063ca64` shows that commit `eb61f11` added five lines describing the restart at `doc.go:938-943`.
    - Commit `063ca64` then deleted them to keep the file within the 1000-line cap. `doc.go` is now exactly 1000 lines (`wc -l`).
    - The left-out paragraph is therefore known, not accidental.
    - `PATTERN-code-conventions` says a package's `doc.go` documents that package.
  - Fix: restore a short account of the restart in the triage-agent section. Free the lines by shortening or moving other prose in that file, or move the triage-agent section to a sibling package-doc file. Do not drop the account.

Tool calls:
1. grep for `TriageAgentDeps{` constructions, the triage lines in `dobbyengine/doc.go`, and files naming the new symbols. My context had none of the callers outside the diff and none of the package doc's triage section.
2. Read the `dobbyengine/doc.go` triage-agent section, grep docs/ and pattern/ for triage-agent conclusion wording, and read `primeShuttleRunner` / `primeAccess`. I needed the section's exact text, the other docs describing the behaviour, and whether the probe's runner matches the start's runner.

I created no throwaway repositories.
