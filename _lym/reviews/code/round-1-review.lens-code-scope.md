```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points and report any change no goal point asks for, or any goal point no change builds.

**Goal points.** The answer key is the decision record alone. It has no `Added after Discussion` entries.

- **G1 (D1 install steps):** show the commands, with the apt install naming the most it may install; ask `Install? [y/N]`; run on yes; re-check every item; print the result.
- **G2 (D2 whole):** install only with a terminal on stdin and stdout and a typed `y` or `yes`; no flag skips the prompt; without a terminal, print the commands and install nothing; the terminal test and the prompt are deps seams.
- **G3 (D3 whole, plus D6's apt items):**
  - the apt route: update, candidate query, one install, below-floor handling, no install when nothing is left, and the no-apt-get case;
  - the command route through `bash -o pipefail -c` in table order, with the `bin_dir` lead on `PATH`;
  - failures reported, with the next step still running;
  - a program still missing after exit 0 reported with the command's output and the directory variables.
- **G4 (D7):** every apt-get call and install command goes through the runner; the terminal, prompt and installs are seams of the verb's deps.
- **G5 (Delivers):** `docs/getting-started.md` names the verb.
- **G6 (Delivers):** the survey's preamble and its `docs/research/README.md` index entry name gap 5 as acted on.
- **G7 (Delivers):** the `internal/machinecli` package doc names the `setup` verb and its terminal gate.
- **G8 (Exports):** the install flow in `machinesetup`, wired by machinecli's production deps.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| C1. `internal/machinesetup/install.go`: `Setup`, `planInstall`, `commands`, `runApt`, `aptCandidates`, `debianUpstream`, `runCommands`, `installDirSettings`, `InstallProblem` | G1, G3, G8 |
| C2. `internal/machinesetup/probe.go`: `RunInstall`, `stdioIsTerminal`, `confirmAtTerminal`, `HostDeps` filling the new seams | G2, G4 |
| C3. `internal/machinesetup/report.go`: `Terminal`, `Confirm`, `Install` and `Getenv` added to `Deps`; the install fields added to `Result`; unexported route fields added to `Item` | G2, G4 (seams), G1 (result fields), G3 (routes) |
| C4. `internal/machinesetup/items.go`: `versionLineOf`, `candidateFloor`, and the apt, install and `bin_dir` route fields on items | G3 (judging a below-floor candidate; D6's apt items git, tmux, build-essential, gh, curl) |
| C5. `internal/machinecli/setup.go`: `runSetup` calls `Setup`; comments updated | G8 |
| C6. `internal/machinecli/doc.go`: Setup section names the install and its terminal gate | G7 |
| C7. `internal/machinecli/cli.go`: group and verb `Short`/`Long` help | Forced by C1/C2: the help said "installs nothing" |
| C8. `internal/machinesetup/doc.go`: Install and Seams sections | Forced by C1/C2: the doc said "installs nothing" |
| C9. `internal/machinesetup/install_test.go`, plus the fake's extensions and the omega row in `report_test.go` | The acceptance criteria' table test for G1–G4 |
| C10. `internal/machinecli/setup_test.go`: the new seams filled in | Forced by C3 |
| C11. `docs/getting-started.md` paragraph | G5 |
| C12. `docs/research/harness-gap-survey.md` outcome (status stays `open`) and the `docs/research/README.md` index entry | G6 |

**Goal points and the changes that build them**

| Goal point | Built by |
|---|---|
| G1 | C1, C3 |
| G2 | C1 (`Setup`'s terminal and answer gate), C2, C3 |
| G3 | C1, C4 |
| G4 | C2, C3 |
| G5 | C11 |
| G6 | C12 |
| G7 | C6 |
| G8 | C1, C5 |

Every goal point is built, and every change traces to a goal point or is forced by one that does.

**Findings:** none.

Notes on calls I made:
- **Second runner:** `RunInstall` sits beside `RunProbe`, while D7's prose says "one runner". I raised nothing. G4 itself names the "installs seams" apart from the runner, and the D sections other than the Goal are the writer's claim, not the measuring stick.
- **Table programs with `apt`:** they join the apt route through `programItem` setting `apt`. That falls inside G3 ("every missing package"), so it is not unrequested scope.
- **Outside this lens:** `docs/overview.md:1175` still says "it installs nothing". The diff leaves it stale, but no goal point lists that file, so it belongs to the affected-set lens.

Tool calls: none. Every file this lens needed was already in my inherited context. I created no throwaway repository.
