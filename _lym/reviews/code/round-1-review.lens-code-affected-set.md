```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set — per change, the affected set found, covered or not.

**Per change**

- **Shuttle start colour removed** (`typeStartupColor`, `typeColor`, `Runner.TypeColor`, `Engine.ColorSequence`, `Spec.ColorByCaller`, `claudeengine/color.go`, codex/fake/shuttlefake stubs):
  - Covered: callers in `run.go`, `accountrelaunch.go`, `orchcli/start.go`; dispatch, run, session, start, codex pane and shuttlefake tests; `claudeengine` doc; `engine.go`/`spec.go` docs.
  - Not covered: `internal/loomcli/integration_driverbootstrap_test.go` (stub script), `internal/loomcli/smoke_driverstrand_test.go` (stub comment), `internal/shuttlecli/smoke_paste_test.go` (probe).
  - No PATTERN.md entry, `pattern/` file, spec, stencil or doc outside `docs/research` mentions it; research studies are dated records, not flagged.
- **Creel `color` command removed:** covered — `command.go` validate and message, `creelcli` delivery and tests, smoke test, `creelengine/doc.go` closed set, journal fold test. Journal fold does not validate the command, so an old record still folds; delivery behaviour is the correctness lens's.
- **Orch watcher colour steps removed** (`StrandColor`, `State.ColorStrand/ColorLaunchedAt`, `ReloadStepColor`): covered — `orchcli/session.go`, `orchengine/doc.go`, `state.go`, watcher/compact/watchloop tests. Removed JSON keys in an old state file are ignored by `state.ReadJSON`, consistent with PATTERN-tolerant-records. No config key fed the colour.
- **Computed-rm row rewritten** (`rmCommandPattern` → `computedRmPattern`, one pattern): covered — `Row.Patterns` keeps its every-pattern-must-match meaning; claude settings golden regenerated; codex renders `row.Patterns` generically (`codexengine/guards.go:103-111`). Not covered: `docs/overview.md:761` description; PATTERN-file-length ratchet entry for `rows.go`.
- **File-length ratchet:** `watcher.go` (1669) and `run.go` (1989) entries match; `internal/shellguard/rows.go` does not (finding 1).
- **Commit messages:** Root-Cause trailer present on 9ab1911bf; no `Pattern-Departure:` or `Loosened-Check:` trailers in the range; no declared PATTERN changes.

**Findings**

1. **BLOCKING | design | `internal/shellguard/rows.go`** — `rows.go` grew from 1049 to 1050 lines, but its ratchet entry in `cmd/lym/filelength_test.go:63` is still 1049; PATTERN-file-length says a listed file may only shrink, and the tier0 test's `lineCount` (`filelength_test.go:75`) counts 1050. Fix: shrink `rows.go` by at least one line (e.g. fold the `computedRmPattern` doc comment), not raise the entry. Evidence: `git show e8497a1f:internal/shellguard/rows.go | wc -l` → 1049; working tree → 1050; ratchet line `"internal/shellguard/rows.go": 1049`.

2. **BLOCKING | design | `internal/loomcli/integration_driverbootstrap_test.go:47-71`** — The stub driver script prints the box, then `IFS= read -r line` waiting for "the one typed line … the `/color` command shuttle types", and only after that checks the release file and writes the drive report. The diff removes that typing (`run.go` hunk at old 850-862: `typeStartupColor` gone, nothing typed when `PromptLine == ""`), so the `read` never returns and no report is written: `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver` (tier 2) fails deterministically — confirmed by the handler's `lym gate test --tier 2 ./internal/loomcli` run ("no single drive-report-*.md file appeared … within 10s" at line 196). Fix: drop the `read` and the second `box` from the stub and update the doc comment at lines 47-51.

3. **LOW | consistency | `internal/loomcli/smoke_driverstrand_test.go:83-84`** — Comment still says "The one typed line is the `/color` command shuttle types" and that the script prints the fixture again after reading it; nothing is typed now, so the script's `read` blocks forever (the test still works only because the script sleeps anyway). Fix: remove the `read` and second `box` from the script and rewrite the comment.

4. **LOW | consistency | `docs/overview.md:761`** — Still describes the computed-rm guard as denying "an `rm` on a computed path (a command substitution or a variable expansion in the command)"; the diff narrows it to an expansion among the `rm` command's own arguments, so this repository doc describing the changed behaviour is now wrong. Fix: reword to "in the `rm` command's own arguments".

5. **NIT | consistency | `internal/shuttlecli/smoke_paste_test.go:76,138-146`** — The tier-3 paste-submit probe still pastes `/color green`, a slash command lym no longer sends; it still tests paste-submit of a slash command, but switching to a command lym still sends (e.g. `/reload-plugins`) keeps the probe on lym's own path.

**Tool calls**
1. Grep across `pattern/`, PATTERN.md, specs, stencils and docs for colour leftovers plus shellguard doc/tests for computed-rm, codex rendering, `Strand.Color` readers — context held no doc/pattern search.
2. Grep for goldens holding the rm pattern, the `Row.Patterns` contract, codex guard files, and docs naming the computed-rm guard — to find readers of the changed pattern.
3. Read of `codexengine/guards.go` pattern rendering and the `docs/overview.md` guard paragraph — to confirm how codex consumes the pattern and what the doc says.
4. `git show` base `rows.go` line count, working-tree count, and the filelength test's counting rule and tier — context had the ratchet value but not the base length or counting rule.

No throwaway repositories created.
