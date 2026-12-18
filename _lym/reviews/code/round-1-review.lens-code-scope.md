```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to a goal point of the board entry, and checks each goal point for the change that builds it.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the three `## Idea` bullets under `## Goal`:
- **G1:** the dobby never runs in a pane's memory scope. However it is started, it gets its own scope with a cap sized for its runs.
- **G2:** when the prime's dobby is gone, lym notices within minutes and either starts it again or mails the orch once. The check runs in the orch's watcher.
- **G3:** the dobby's log records why the previous dobby ended when lym can know it, such as an OOM kill in its scope.

**Changes mapped to decisions**
- **C1 — the dobby moves into its own capped scope.** Traces to G1.
  - Hunks: `internal/beamcli/dobbyscope.go` (new), `internal/beamcli/cli.go:689` (wiring), `internal/dobbyengine/scope.go` (`confine`, `ScopeUnit`), and in `internal/dobbyengine/loop.go` the `Deps.Confine` field, the `d.confine` call and the `cgroup` field.
  - Also: `proc.ProcessCgroup` and its Linux and Windows platform functions, plus the `processOOMKillsPlatform` refactor.
- **C1a — the config key `beam.dobby_memory_max_mib`.** Forced by C1, since the cap needs a size. Hunks: `config.go`, `keynames.go`, `template.yaml`, `config_test.go` and `configreg_test.go`.
- **C1b — package docs for C1.** Forced by C1:
  - `internal/beamcli/doc.go`
  - `internal/dobbyengine/doc.go:62`
  - `internal/proc/doc.go`
- **C2 — the predecessor's OOM kill is logged.** Traces to G3.
  - Hunks: `State.Cgroup` in `internal/dobbyengine/state.go`, the `Deps.OOMKills` field, the `recordStart` changes in `loop.go`, and `logPreviousEnd` and `recordCgroup` in `scope.go`.
  - Also: `dobbyengine/doc.go:63`, and the new subtest and file header in `loop_test.go`.
- **C3 — the prime's watcher checks the dobby.** Traces to G2.
  - Hunks: `internal/orchengine/dobbywatch.go` with `dobbywatch_test.go`, `internal/orchcli/dobbywatch.go`, and `internal/orchcli/watch.go:353-355`.
  - Docs: `internal/orchcli/doc.go` and `internal/orchengine/doc.go`.
- **C3a — the pattern's list of unbounded waits.** Forced by C3, since the pattern lists every unbounded wait. Hunk: `pattern/PATTERN-daemon-wakeups.md`.
- **C4 — two reflowed paragraphs in `internal/dobbyengine/doc.go`.** Traces to no decision, and no traced change forces it.
  - The hunk at about line 356 (the chase paragraph) only rejoins two lines.
  - The hunk at about line 522 (the batched report) also drops the words "the orch".

**Decisions mapped to changes**
- **G1:** built by C1, C1a and C1b. The cap is the configurable `beam.dobby_memory_max_mib`, default 16384. Its default is sized from the incident's 300 MB per pass, so I accept that as sizing the cap for its runs. No finding.
- **G2:** built by C3 and C3a. The start goes through `BeamUpWorktree`, and the orch gets one line telling it of the start or why it failed. No finding.
- **G3:** built by C2. No finding.

**Findings**
1. **NIT, scope** — `internal/dobbyengine/doc.go`, in the hunk at about line 522 (diff piece `003-internal-dobbyengine.diff`, lines 83-84).
   - The line "The hand-backs, chases, run notices, landing notices and lym settles the dobby sends the orch each carry an event class" becomes "…the dobby sends each carry an event class".
   - No goal point asks for this edit, and no traced change forces it. It drops who the dobby sends to.
   - Fix: restore "the orch".
2. **NIT, scope** — `internal/dobbyengine/doc.go`, in the hunk at about line 356 (diff piece `003-internal-dobbyengine.diff`, lines 73-75).
   - The chase paragraph is rejoined onto one line with its wording unchanged.
   - This is an unrequested reflow of text the task does not touch.
   - Fix: revert the hunk.

Tool calls: none.
