```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran a concrete case through each function and branch the diff adds or changes.

**Per function or branch: the case run, and whether it is correct**

- `main` dispatch (`cmd/lym/main.go:86`):
  - `os.Args=["lym"]` is skipped.
  - `["lym","tenter"]` goes to `runTenter(["tenter"])`, where tenter's root `RunE` answers "no verb given" as a usage `*ExitError` with exit 125.
  - A role re-exec gives `roleCommand` = `[argv0,"tenter",role…]` (`command.go:339-341`), and the probes do the same through `commandPath` (`internal/approval/probe_linux.go:42-43`). Each re-enters the dispatch.
  - Correct.
- `runTenter`:
  - `["tenter","run"]`: tenter prints `lym tenter: no program given; usage: …` itself and returns an `*ExitError`. It is not printed again, and the status is 125. Correct.
  - A dangling `--set` flag: `SetFlagErrorFunc` turns it into a usage `*ExitError`. Correct.
  - A Cobra-own error that is no `*ExitError`: it is printed once as `lym tenter: <err>`, and `ExitStatus` answers 125. Correct.
- `Look`:
  - Production on Linux: `selfexec.LymBinary` answers the path of `os.Executable`. When the binary file has been replaced, Go trims ` (deleted)`, so the new binary is found. If resolving fails, `Look` answers `""`. Correct.
  - Off Linux it answers `""`. Correct.
  - Under go test: a stub on PATH answers its path, and none on PATH answers `""`. Correct.
- `LineWithEnv` and `runArgs` / `Argv`: `Tenter="/opt/bin/lym"` with `Values{bolt,worktree}` gives `'/opt/bin/lym' tenter run --set … -- …`, and `Argv` gives `tenter run --set …`. Correct.
- `Unwrap`, each shape:
  - New shape `'/opt/bin/lym' tenter run -- 'sh' -c '…'`: unwrapped. Correct.
  - Old shape `'/x/tenter' run …`: the `TrimPrefix` is a no-op and the line unwraps. Correct.
  - Old shape with `TENTER_CONFIG_DIR` and `--set` pairs: unwrapped. Correct.
  - `'/x/lym' tenterrun --`: `CutPrefix(" run")` fails on `run --`, so the line comes back unchanged with false. Correct.
  - `'/x/lym' runx -- …`: fails at the ` -- 'sh' -c ` check. Correct.
  - `'/x/lym' reed run`: refused. Correct.
  - `'/x/lym' tenter tenter run`: refused. Correct.
  - Empty line: `skipQuoted` finds no quoted word, so the line comes back unchanged with false. Correct.
  - Unclosed quote: refused. Correct.
- `checkOf` with `notEnforcedPrefix` = `lym tenter: not enforced: `:
  - tenter's `printLine` writes `at.name` = `root.CommandPath()` = `lym tenter`, then `: `, then the error text with its leading `tenter: ` trimmed (`command.go:347`, `:515`). The resulting line matches. Correct.
  - Status 125 is a refusal. Correct.
  - Status 126 is wrapped as "the start's shell exited 126". Correct.
- `Absence`:
  - Production on Linux: the text says the lym binary's path does not resolve, which is the only way `Look` answers `""` there. Correct.
  - Under go test: `Look` answers `""` when no `tenter` is on PATH, yet `Absence` still blames the lym binary's path. The reason is misreported (NIT below).
- `ApproveLine`: with an empty `ConfigDir` it gives `` `lym tenter approve` in the start's worktree ``; with one set it gives `` `TENTER_CONFIG_DIR=<dir> lym tenter approve` ``. Correct.
- `codeRunConfinement` when `look()` answers `""`: the error carries `Absence` and the new way forward. Correct.
- `checkStart` on an error that is not a refusal: it names the `confinement.Tenter` path, which is non-empty there. Correct.
- `readWrapperState`, `fdinfoFlags`, `reportWrapperState` and `TestTenterWrapper_…`:
  - A field `flags:\t02100002` parses as octal and has the close-on-exec bit set, so it is skipped. Correct.
  - When the descriptor `ReadDir` read through is gone, the `ErrNotExist` branch skips it. Correct.
  - Non-close-on-exec descriptors the parent passes on occupy the same numbers in the child. A leak can therefore never land on an excluded number, so the comparison by number is sound.
  - `LYM_LOG_FILE` makes `logger.init` call `os.OpenFile` (`logger.go:300-323`), so that branch runs.
  - The environment check is exact. A failure of the child is fatal.
  - Correct.
- `TestMain` branch: it reports before `HermeticGitEnv`. Correct.
- `areaContract` passes `nil` placeholders to the new `ContractOf` argument. Correct.

**Findings**

1. NIT, consistency. `internal/tenting/tenting.go`, `Absence` (diff lines 418-425) together with the test-only branch of `Look` (lines 358-364). Under go test, `Look` answers `""` when no `tenter` stub is on PATH, but `Absence` still says the path of the running lym binary does not resolve. Any test that asserts on that refusal text therefore sees a misreported reason. Production is unaffected.

No other wrong result, swallowed error or inconsistent state turned up in the changed code.

Throwaway repositories created: none.

Tool calls:
1. A grep of the tenter module's `internal/approval` and `cli` for its `/proc/self/exe` and `os.Args` re-exec sites. My context lacked how the probe roles build their argv, which is one hop beyond the dispatch.
