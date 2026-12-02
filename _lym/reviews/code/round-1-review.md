---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: docs/research/gate/septim-farm-tmux-tier-2026-12-02.md:26
    summary: "The \"Result in short\" claims cover every failing test, but the run table holds three tests and the report's own \"What was not covered\" says the rest is unmeasured"
    fix: "In docs/research/gate/septim-farm-tmux-tier-2026-12-02.md, replace lines 26-28 (from \"The namespaces, the masks,\" to \"once the two variables are set.\") with: \"The namespaces, the masks, the seccomp filter and the drop to `lymfarm-run` play no part in the tests that were run: `TestEnsureShellWindow_RealTmux` and `TestRepairNames_OnRealPanes` fail as `lymfarm-run` with none of them (runs 3 and 9), and each of the three failing tests passes under the full runner once the variables it needs are set (runs 4, 10 and 11).\" Keep it under 120 characters a line by breaking at the colon and before \"and each\"."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/gate/septim-farm-tmux-tier-2026-12-02.md:130
    summary: The 16-minute explanation rests on plain-mode waits (run 3), while the report's own run 2 shows a farm run under the runner fails at once with no wait
    fix: "In docs/research/gate/septim-farm-tmux-tier-2026-12-02.md, section \"The test binary that held its slot for 16 minutes\", replace the sentences \"A package with many such waits can run far longer than its expected time, which fits the `reedengine.test` that idled for over 16 minutes.\" with: \"A farm run uses the runner, where run 2 showed no such wait, so these waits do not explain the `reedengine.test` that idled for over 16 minutes; what held it was not found.\" Keep the next line, \"That run was not reproduced, ...\", and keep every line under 120 characters."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:18
    summary: "The change description says `TestEnsureShellWindow_RealTmux` passed once SHELL and LANG=C.UTF-8 were set, but run 4 set only SHELL=/bin/sh"
    fix: "In _lym/landing/summary.md, replace lines 18-20 (\"Under the farm's real runner they passed once `SHELL` and `LANG=C.UTF-8` were set:\" through \"from 9 of 10 failing to 10 of 10 passing.\") with: \"Under the farm's real runner they passed once the variables were set: `TestEnsureShellWindow_RealTmux` went from 8 of 8 subtests failing to 8 of 8 passing with `SHELL` alone, and `TestRepairNames_OnRealPanes` from 9 of 10 failing to 10 of 10 passing with `SHELL` and `LANG=C.UTF-8`.\" Break the lines at the colon and before \"and\"."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/README.md:122
    summary: "The research index's gate section lists every report in docs/research/gate/ except the new septim-farm-tmux-tier-2026-12-02.md"
    fix: "In docs/research/README.md, section \"## gate — where gate runs execute\", add after the `septim-farm-trial-2026-12-02` bullet: \"- [septim-farm-tmux-tier-2026-12-02](gate/septim-farm-tmux-tier-2026-12-02.md) — why tmux-tier tests fail on the farm on Septim: no `SHELL` and no UTF-8 locale in a run, and the proposed fix.\""
---

### [MEDIUM] The headline claims more than the run table measured

**Location:** `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md:26`

**Issue:** Lines 27-28 say "each failure happens the same way as `lymfarm-run` with none of them, and each failing test passes under the full runner once the two variables are set".
The table holds three of the trial's failing tests, and `TestStrandWindowTarget_RealTmux` never ran in plain mode.
`TestEnsureShellWindow_RealTmux` passed with `SHELL` alone (run 4), not with "the two variables".
The report's own "What was not covered" section (line 142) says whether the variables clear every failure is not measured, so the headline contradicts it.

### [LOW] The 16-minute explanation contradicts the report's own run 2

**Location:** `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md:130`

**Issue:** The section attributes the idle to 90 s waits seen in plain mode (run 3), then states at line 132 that under the runner the same subtests failed at once (run 2).
A farm run uses the runner, so by the report's own evidence the waits are not on the farm's path, and "which fits" is not borne out.
The section already marks the idle as unreproduced; the fix keeps that and drops the contradicted explanation.

### [LOW] The change description misstates run 4's environment

**Location:** `_lym/landing/summary.md:18`

**Issue:** The description says both tests passed "once `SHELL` and `LANG=C.UTF-8` were set", naming `TestEnsureShellWindow_RealTmux`'s 8-of-8 pass.
The report's run table shows that pass came from run 4, with `SHELL=/bin/sh` and no `LANG`.

### [LOW] The research index misses the new report

**Location:** `docs/research/README.md:122`

**Issue:** `docs/research/README.md` indexes every study by topic, and its gate section lists the other four reports in `docs/research/gate/`, the trial this report follows up included.
The diff adds the report without an entry, so the index no longer covers the folder.

## Rejected

- The proposed fix's test claim (report line 151-152): `ACommandGetsTheRunsEnvironmentOverTheSentOne` checks every `runSettings` entry, the run marker and the slot (`internal/farmserve/runner_integration_linux_test.go:193-258`), and it sends no `SHELL` or `LANG`, so base-environment entries would show through to its `env` output; no defect.
- The proposed fix's override claim (report line 149): `replaceEnv(baseEnv, request.Env)` at `internal/farmserve/runner.go:133` lets a sent entry replace a base one, and `farmEnv` sends no entry the session holds unchanged; the claim holds.
- Code citations: `runRequest`, `runSettings`, `farmEnv`, `createRunUser` with `runUserShell = "/usr/sbin/nologin"`, the three reed formats ending in tab-separated title, command and start command, `shellOptionArgvs` pinning after session start, `bootOverallTimeout = 90 * time.Second`, and the `kill -ABRT $$` and `kill -SEGV $$` test lines all match the tree.
- Names of the tooling: the report names the farm, the gate's tiers, reed and `lymfarm`, which are this repository's own subject; it names no board entry, Sketch, decision record or run.
- Scope and cap: the diff is one new doc with no code or test change, as both added entries require, and its twelve single-test runs sit within the cap of 20; the unreproduced 16-minute idle and the untraced `lymfarm` signal 11 are stated as unmeasured.
- Line length: the two lines over 119 characters are table rows, which the length rule exempts.
- Merge danger: `two-way` with blast radius `docs` fits a diff that adds one Markdown file.
