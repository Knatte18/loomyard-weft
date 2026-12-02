---
round: 1
focus:
  - "Scope: the diff is one new file, `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md`. Check that it changes no code or test, as the two Added-after-Discussion entries require, and that the report names cause, evidence and proposed fix."
  - "Code citations: check each symbol and path the report cites against the tree (`runRequest`, `runSettings` in `internal/farmserve/runner.go`, `farmEnv` in `internal/gatecli/farmattempt.go`, `createRunUser` with `--shell /usr/sbin/nologin` in `internal/farmserve/launch_linux.go`, `serverPaneFormat`, `windowPaneFormat`, `paneListFormat` in `internal/reedengine`). Does each exist and do what the report says: the run environment is PATH plus sent entries, `SHELL` is never sent, the formats end in tab-separated title, command, start command?"
  - "Claims vs evidence: does the run table support each causal claim (cause 1 from runs 2 to 4 and 12, cause 2 from runs 5 to 10, sandbox innocent from run 3 vs run 2)? Look for a claim the table does not bear out, such as the 'passes under the full runner once the two variables are set' line, which only covers the tests actually run."
  - "Proposed fix: is it consistent with the code it names, in particular that a sent entry can override a base-environment `SHELL` or `LANG`, and that `TestRunnerMode` subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne` exists and checks the runner's set entries? The decision record names the fix as SHELL and LANG=C.UTF-8 in the runner's base environment."
  - "Names of the tooling: does the report, a repository document, name the tooling that wrote it (board, Sketch, decision record, run, gate tiers of that tooling) rather than its own subject? Farm and gate material the repository itself holds is its subject."
  - "Cap and honesty: the record caps single-test runs on Septim at 20; the report lists twelve. Check that the 'What was not covered' section and the unreproduced 16-minute idle and `lymfarm` signal 11 explanations are stated as unmeasured and not as findings."
---

The diff is documentation only, so the code-review dimensions about tests, loosened checks and root-cause trailers have little to hold.
The main risk is a report claim the tree or the run table does not support.
