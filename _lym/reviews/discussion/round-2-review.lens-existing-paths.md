```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced the paths the record's decisions run into in the code that already runs, and judged whether each decision survives them. Four findings: two BLOCKING, one MEDIUM, one LOW.

**Paths traced**

- **D1**
  - `buildsFirst` (`internal/gatecli/build.go:119`) reads only `tier.SharedBuild`. It is called at `run.go:649`, `farmroute.go:411` and `farmroute.go:541`.
  - Red-first never reaches the farm (`farmroute.go:170`), so only `run.go:649` meets the row's "red-first runs the shared build" field. Survives once `buildsFirst` reads the row.
- **D1/D6**: `farmLanguage` (`farmroute.go:141-146`) defaults to Go for an unknown scoper. Survives, since the row replaces that map.
- **D3, local**
  - The trx results directory is made per command step and removed after counting (`tierrun.go:807-839`). A junit file can follow the same path. Survives.
- **D3, farm**
  - The hub renders the commands with `run.args` (`farmattempt.go:255`) and sends them as finished `TierCommand.Line` strings (`farmattempt.go:260`).
  - The farm runner runs those lines as given (`farmserve/runner.go:173-179`) and makes the run's temp directory only at run time (`runner.go:126`). Breaks (F-EP2).
- **D3, farm bar**: the multi-invocation bar applies to vstest only (`farmroute.go:182`). Breaks for a pytest tier with several invocations (F-EP2).
- **D3**: `farmRerunCause` and `runnerCrash` (`tierrun.go:651-656`) treat only exit codes 128 and up as signals, so pytest's exits 2–5 never read as a crash. Survives.
- **D4**
  - The red-first judge receives only the gate call's exit code and its captured output (`redfirstdotnet.go:126`, `:131`). The results file is deleted after counting (`tierrun.go:839`).
  - D3 turns exit 5 into a pass at the call's exit. Breaks (F-EP3).
- **D4**: under a checkout root, `run.go:127` opens the green record against the worktree root before `run.go:129-130` swaps in the checkout, and red-first sets `noCarry`. Survives.
- **D6**
  - The listener resolves the toolchain once, at its start, in the anchor (`farm.go:139-144`, extras at `:154` and `:196`). Only that toolchain's distribution is provisioned (`farmlisten/provision.go:114-125`).
  - Each attempt names the worktree's toolchain (`farmattempt.go:184`, `:437`), and the runner refuses a version the farm does not hold (`runner.go:233-236`). Breaks (F-EP1).
- **D6**: the toolchain version becomes a directory name and must pass `validVersion` (`runner.go:229-233`). Breaks in a small way (F-EP4).
- **D6**: tool skips come only from the go-json counter (`counters.go:485`), so for a pytest tier `farmPrograms` and the carried tool-skip check (`farmroute.go:443-455`, `:464`) see no skips. Survives, but has no effect for pytest.
- **D7**: `missingDependencies` (`farmserve/language.go:74-97`) checks dependencies through `HeldFiles`, with the held marker written last (`farmwire/dependency.go:107-113`). A marker per name and version fits. Survives.
- **D2/D8**: the untracked-file check before and after a run (`farmroute.go:575-583`, `run.go:654`) sees pytest's `__pycache__` and `.pytest_cache` unless they are gitignored. D8 asks for that entry. Survives with D8.

**Findings**

**F-EP1** — BLOCKING, design, `decision-record.md#D6`
- **Summary**: The farm only ever holds the toolchain the listener resolved once, in the anchor, at its start. A Python attempt names the worktree's own `.venv` toolchain, so a farm that holds only the anchor's version refuses every such attempt.
- **How it breaks**:
  - Under D5, each worktree has its own `.venv`, made by `gate.build`.
  - The prime holds a `.venv` only if a build ran there. Without one, `uv python find` in the anchor gives some other interpreter, or a system Python, which fails resolution and leaves a toolchain with no version.
  - The version string also carries the uv version.
  - A refused attempt has no verdict ("the farm could not run it") and reruns on this machine after every farm attempt. The record says nothing about this path.
- **Fix**: D6 must name what the anchor resolves (the anchor needs a `.venv`, or another resolution), or resolve and provision per attempt.
- **Evidence**: `internal/gatecli/farm.go:139-144`, `:154`, `:196`; `internal/farmlisten/provision.go:114-125`; `internal/gatecli/farmattempt.go:184`, `:437`; `internal/farmserve/runner.go:233-236`.

**F-EP2** — BLOCKING, design, `decision-record.md#D3`
- **Summary**: "The farm renders `--junit-xml` with that path" has nothing in the farm to render into.
- **How it breaks**:
  - The hub renders every farm command line from `run.args`, which lack the gate's words, and sends the finished line.
  - The farm runs the line as given. The farm's temp-directory path does not exist until the run starts, so the hub cannot name it.
  - D3 names no channel, such as an environment variable the farm sets and the shell expands in a word the hub renders.
  - A pytest tier with several invocations would write one path again and again, because the multi-invocation bar covers vstest only.
- **Evidence**: `internal/gatecli/farmattempt.go:255`, `:260`; `internal/farmserve/runner.go:126`, `:173-179`; `internal/gatecli/farmroute.go:182`; `internal/gatecli/tierrun.go:812`.

**F-EP3** — BLOCKING, design, `decision-record.md#D4`
- **Summary**: D4 judges by pytest's exit code and the JUnit XML, but neither reaches the red-first judge through the existing path.
- **How it breaks**:
  - The judge receives the gate call's exit code and captured output only.
  - The results file is deleted after counting.
  - D3 makes pytest's exit 5 read as a pass at the call's exit. A marker-deselected test therefore reads green on the base, and red-first refuses it instead of leaving it unjudged.
  - Exits 2, 3 and 4 collapse into the gate's own failure exit.
- **Fix**: D4 must state the channel: the counter's discovered count and failure names in the captured output, as `gateslot.TierDiscovered` and `TierFailureNames` give for dotnet, or a returned verdict.
- **Evidence**: `internal/gatecli/redfirstdotnet.go:126`, `:131`, `:312-319`; `internal/gatecli/tierrun.go:836-839`; `decision-record.md` D3 lines 89-90 and D4 lines 124-128.

**F-EP4** — LOW, design, `decision-record.md#D6`
- **Summary**: The python toolchain version is taken "as its `--version` prints it", which is `Python 3.12.7` with a space, and then has the uv version appended. The farm uses the version as a directory name and checks it with `validVersion`. D6 names no normalized form.
- **Evidence**: `internal/farmserve/runner.go:229-233`; `decision-record.md` line 164.

**Tool calls**

1. Grepped `farmroute.go` for its counter checks, the body of `untrackedFiles`, and the farmserve files that set `StrayFiles`. Needed to trace the stray-file and counter readers, which the manifest lacked.
2. Grepped `runnerCrash` and the tool-skip producers in gatecli. Needed to check how the farm-rerun and tool-skip readers treat pytest's exit codes, which the manifest lacked.

I created no throwaway repositories.
