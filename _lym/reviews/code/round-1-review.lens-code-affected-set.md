```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find everything outside the touched lines that reads, asserts or describes it, and flag anything the diff leaves wrong.

**Per change, the affected set and whether it is covered:**

- **Change 1: `SHELL=/bin/sh` and `LANG=C.UTF-8` added to `baseEnv`** (`internal/farmserve/runner.go:129-133`, constants `runShell` and `runLocale` at `:30-37`).
  - Reaches every command through `replaceEnv(baseEnv, request.Env)` (`runner.go:148`). The sent entries still override it, because `replaceEnv` drops a base entry the sent list names (`runner.go:227-238`). Covered.
  - Reaches the prebuild through `attempt.BuildEnv = baseEnv` (`runner.go:172`), which gets `Final.Apply` (`internal/gaterun/attempt.go:93-96`). The build also gets the two variables. Nothing reads or asserts the build environment's contents, so nothing is left wrong.
  - On the sender side, `farmRunRequest` sends gate-set names plus the session entries that changed (`internal/gatecli/farmattempt.go:103-111`). It needs no change.
  - The `runRequest` doc comment was updated (`runner.go:95-99`). Covered.
  - The package doc was updated (`internal/farmserve/doc.go:195-196`). Covered.
  - `TestRunnerMode` / `ACommandGetsTheRunsEnvironmentOverTheSentOne` asserts both values (`runner_integration_linux_test.go:238-239`). Covered.
  - `pattern/PATTERN-gate-farm.md:17` says only that "a run's … environment kept in the run" is held by `TestRunnerMode`. That stays true.
  - No other doc describes the runner's environment. `docs/gate-farm.md` and `docs/sandbox-howto.md` have none. `internal/gatecli/tierrun_memorycap_linux_test.go:44` uses "only PATH" about something else (systemd-run).
  - `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md:69,90` says the runner sets no `SHELL` or `LANG`. It is a dated measurement report, which the prose exception for measurement reports covers, so going stale is expected. Not left wrong.
- **Change 2: comment re-breaking** (commit 1d37c9bab, `doc.go` and `runner.go`). Only comment text changed, so nothing outside the touched lines depends on it.
- **Declared PATTERN changes:** the directive declares none, so nothing needs to land.
- **Commit messages and departures:**
  - 9d17be8c5 has a `Root-Cause:` trailer. There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and none is needed: the test only gains assertions.
  - 1d37c9bab has no trailers and needs none.
- **Stencil wording:** the diff touches no stencil.
- **Repository rules:** `PATTERN-code-conventions` requires a value that can go stale to be one named constant. The shell path and locale are the named constants `runShell` and `runLocale`. Covered.

**Findings:** none.

**Tool calls:**
1. Grepped repo docs and code for other descriptions of the farm run environment and for `SHELL`/`LANG` uses in the farm packages. The manifest named no docs beyond `doc.go`.
2. Grepped the Septim research report and `tierrun_memorycap_linux_test.go` for statements about the runner's environment. Call 1 found them; the manifest did not include them.
3. Grepped `docs/gate-farm.md` and `docs/sandbox-howto.md` for environment descriptions. These are farm docs outside the manifest.

I created no throwaway repositories.
