```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, find every caller, test, doc and rule that reads it, and flag any the diff leaves wrong.

**Affected set per change**

- **`machinesetup.Setup` replaces `Report` in `runSetup` (internal/machinecli/setup.go:21):**
  - Callers: `runSetup` is the only one outside the package. The grep for `machinesetup.Report(` found no other caller. Covered.
  - Output: `install_commands`, `install_skipped`, `installed` and `install_problems` sit inside the `setup` field of the envelope. `output.Ok` and `output.ErrFields` marshal them whole. The readable summary (`internal/output/summarywriter.go` → `Summary`) renders every field of the envelope generically, so they reach the operator at a terminal too. Covered.
  - Tests: `internal/machinecli/setup_test.go` gives `TestSetup_ExitsNonZeroWhileAnItemIsMissing` the four new seams. Covered.
- **New `Deps` fields `Terminal`, `Confirm`, `Install` and `Getenv` (report.go:84-92):**
  - Hand-built `Deps`: `internal/machinecli/setup_test.go:19` and the fake in `report_test.go`. Both are updated.
  - `HostDeps` (probe.go:51) fills all four. `setupDeps` (machinecli/setup.go:36) builds on `HostDeps`. Covered.
- **`RunInstall`, a new child-process runner (probe.go:75):**
  - Against `pattern/PATTERN-child-processes.md`: it logs the spawn and the end through `logger.Info` and waits through `cmd.Run`. It is not a run's process, so `runproc` does not apply. Covered.
  - `machinesetup/doc.go` and its `# Seams` section name it. Covered.
- **`golang.org/x/term` import:** already a direct dependency in `go.mod:21`, and `clihelp/readable.go` already uses it. Covered.
- **The verb's help (`cli.go` `Short`/`Long`), `machinecli/doc.go` and `machinesetup/doc.go`:** all updated to describe the install and the terminal gate. Covered.
- **The verb's other descriptions in docs:**
  - `docs/getting-started.md`: added. Covered.
  - `docs/research/harness-gap-survey.md` preamble and the `docs/research/README.md` index entry: updated, status stays `open`. This meets PATTERN-research-preamble. Covered.
  - `docs/overview.md:1174-1175`: not updated, still says "it installs nothing". **NOT covered.**
  - `docs/overview.md:399` (directory tree): names the verb only. Still holds.
  - `docs/languages.md:118-130` ("The machine block"): says `lym machine setup` "checks them" and describes the `apt`/`install` routes. That stays true but does not say the verb now runs those routes. It is a weaker stale spot, folded into finding 1 below.
- **The new `omega` row in `setupTable` (report_test.go):** it changes the refusal text that `TestReport/AnUnknownLanguageIsRefusedNamingTheRows` asserts, and that assertion is updated. Covered.
- **Repository rules:**
  - PATTERN-code-conventions: the apt and bash programs and arguments, the answer words and the directory variables are named constants. The prompt header "lym machine setup would run:" is a one-off literal and is not something that can go stale, so no finding.
  - PATTERN-language-table: no row's file-name literal appears.
  - PATTERN-cli-cobra: the verb stays mounted in its existing subtree.
  - No PATTERN changes are declared, so none had to land.
- **Commit messages:** the one commit, `d89ad5ba`, carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and nothing in the range needs one. Covered.

**Findings**

1. **MEDIUM**, consistency, `docs/overview.md:1175`
   - The verb's entry in the overview still says `it installs nothing (internal/machinesetup)` and only "reports what this machine lacks". After this diff the verb installs after a yes at a terminal, so the overview contradicts the verb and the docs the diff did update.
   - `docs/languages.md:120` ("`lym machine setup` checks them") likewise does not say the verb now runs a program's `apt`/`install` route.
   - Evidence: grep output, `docs/overview.md:1174-1175`; `docs/languages.md:118-130`.
   - Fix: update the overview line to say the verb installs what has a route after the operator's yes at a terminal, re-checks, and exits non-zero on the re-check's state. Optionally add to languages.md that the verb runs the `apt`/`install` route after that yes.

**Tool calls**

1. grep for other `machinesetup.Deps{`, `HostDeps` and `Report(` users, the `x/term` line in `go.mod`, and the readable-output hook: to find callers and hand-built `Deps` beyond the diff.
2. grep for files using `UseReadableOutput` and the summary rendering: to learn whether the new result fields reach a terminal operator.
3. Read `internal/clihelp/readable.go`: the context lacked how an operator verb's output is rendered.
4. Read the head of `internal/output/summarywriter.go` and its function list: to confirm nested envelope fields are rendered generically.
5. Bash listing `SummaryWriter`'s functions: to find the renderer's entry point.

No throwaway repository was created.
