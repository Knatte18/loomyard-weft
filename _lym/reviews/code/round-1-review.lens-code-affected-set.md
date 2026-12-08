```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each change the diff makes to everything outside its own lines that reads, asserts or describes it.

**Per change: the set found, and whether the diff covers it**

1. **The `CheckConfinement` removal, and the start refusal lifted.** Readers are the refusal texts in `hubgeom/areaboot.go`, `areacli/guard.go` and `start.go`; the tests `cmd/lym/areahubrefusal_integration_test.go`, `hubgeom/areaboot_linux_test.go` and `areacli/cli_test.go`; the docs `docs/overview.md`, `docs/area-contract.md`, README, the `areacli`, `areaengine` and `hubgeom` doc.go files, and PATTERN.md with `pattern/PATTERN-closed-area.md`.
   - All of these are covered.
   - **Not covered:** `internal/beamcli/doc.go:10` and `internal/beamcli/cli.go:365` (the `lym beam start` help) still say the start refuses until lym calls tenter.
2. **`area.grants` retired, and the grant list moved to `area-<hub key>.grants.yaml`.** Readers are `configreg.go`, `configcli.go`, `configarea.go`, `start.go`, `inside.go`, `show.go`, `geometry.go`, `claudeengine/accountenv_test.go`, `grants_test.go`, `cli_test.go`, `area_test.go`, `docs/overview.md`, `docs/area-contract.md`, `pattern/PATTERN-config-layers.md` and `PATTERN-closed-area.md`.
   - These are covered.
   - **Not covered:** the research study `docs/research/area-outside-needs-survey.md:10`, and its index entry `docs/research/README.md:326`, still say the acted-on results are entries of `area.grants`.
3. **`lym config area` takes grant-list writes over any hub.** Readers are the `configcli` caller, the `guard.go` exemption (which already covers `config area`), `docs/overview.md` and `areacli/doc.go`.
   - **Not covered:** three statements still say the host form takes only `--set enabled=…` and "refuses every other form", with no exception for grant-list writes: `docs/overview.md:1097-1098`, `internal/areacli/doc.go:88` and `internal/areacli/configarea.go:49`.
4. **`Ruleset` builds rules from tenter access names.** Readers are `TestRuleset`, the expectations in `TestArea`, and the "Access by name only" note in the change description.
   - **Not covered:** `TestArea` still asserts EACCES on a regular-file write in the hub's creel directory. The new rule grants tenter's `write` there, and that name covers writing files.
5. **The `lym area show` output** (`confinement` replaced by `contract` and `kernel_refusal`). Readers are `cli_test.go`, `area_test.go`, `docs/area-contract.md`, `docs/overview.md` and the `areacli` doc.go. All covered.
6. **The launcher protocol** (rules sent ahead of the hub root) and **the attach answer's `Rules`**. Readers are `protocol.go`'s `StartRequest` doc, `supervisor_linux.go`, `launcher_linux.go`, the `areaengine` doc.go and `attach.go`. All covered.
7. **Declared PATTERN change, `PATTERN-closed-area`.** It landed in PATTERN.md and in `pattern/PATTERN-closed-area.md` with the declared text. Covered.
8. **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are present. None are needed.

**Findings**

- **BLOCKING · design** · `internal/areacli/area_test.go:868-871` against `internal/areaengine/ruleset.go:70`.
  - **Summary:** the restored `TestArea` asserts `rig.wantProbe(t, "EACCES", "write", filepath.Join(creelDir, "probe-file"))` ("takes the daemon's socket and no other file"). But `Ruleset` now grants `[]string{grantWrite}` on `geom.HubCreelDir`.
  - **Why it fails:** tenter maps `"write"` to `HandledAccess &^ AccessResolveUnix &^ AccessExecute`, which includes the write-file and make-regular-file rights (tenter `internal/grants/grants.go:22`). `TestRuleset` pins the same thing as `writeDir = 1<<16 - 2`. So on a kernel that can confine, the write succeeds and `TestArea` fails.
  - **Also:** the summary's claim that this widening is only "a little wider" lets the area create any file, link or directory in a directory under the host's lym temp root.
- **MEDIUM · consistency** · `internal/beamcli/doc.go:10` and `internal/beamcli/cli.go:365`.
  - **Summary:** both still say the start refuses until lym calls tenter. `cli.go:365` is user-facing help text.
  - **Evidence:** the `sed` output of those lines.
- **MEDIUM · consistency** · `docs/research/area-outside-needs-survey.md:10` and `docs/research/README.md:326`.
  - **Summary:** the study's outcome and its index entry say the acted-on questions are "entries of the area's grant list `area.grants`". This change retires that key and moves the list to the per-user grants file.
  - **Rule:** `PATTERN-research-preamble` asks a change that acts on or replaces a study to update its preamble and index entry. The diff updates neither.
- **LOW · consistency** · `docs/overview.md:1097-1098`, `internal/areacli/doc.go:88` and `internal/areacli/configarea.go:49`.
  - **Summary:** each says the host-shell form of `lym config area` over an area hub "takes a single `--set enabled=…` and refuses every other form". Grant-list writes over an area hub now also run from a host shell.
  - **Evidence:** the lines that follow each statement add the grant-list form, so each passage contradicts itself.

No throwaway repositories were created.

Tool calls:
1. A grep for stale "confinement", "why no area starts" and `area.grants` references across the repository, because my context held only the diff's own files.
2. A grep of docs and `internal/` for descriptions of `lym area show`, the grants file and "refuses every other form", to find unchanged prose describing changed behaviour.
3. A grep of tests for assertions on the changed refusal texts and host inputs, plus a read of `docs/overview.md` 1090-1100, because my context lacked the overview lines next to the diff hunk.
4. Reads of `internal/beamcli/doc.go` 5-14, `internal/beamcli/cli.go` 355-370 and the survey's preamble, to confirm the stale texts the first grep found.
