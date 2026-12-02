```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: trace every change in the diff to the decision that asks for it.

**Decisions** (the board entry's goal points under `## Goal`, plus the record's `Added after Discussion` entries):
- G1. Add `SHELL=/bin/sh` and `LANG=C.UTF-8` to the base environment in `internal/farmserve/runner.go`, so a sent entry can still override them.
- G2. Pin both values in the `TestRunnerMode` subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne`.
- G3. Prove the fix on Septim's farm with one `lym gate test --tier 2 ./internal/reedengine --host farm` call, and record the pass and fail counts in the change description.
- A1 (added after Discussion). The farm proof moves to farm-tmux-rest-diagnose, so this run makes no farm proof call.
- A2 (added after Discussion). No test seam: the red-first overlay cannot reach the lymfarm binary that `TestRunnerMode` builds.

**Each change and what it traces to:**
- C1. `runner.go:30-37` adds the constants `runShell` and `runLocale`, and `runner.go:129-133` adds both to `baseEnv`, ahead of `replaceEnv(baseEnv, request.Env)` at `runner.go:148`. This traces to G1. Because the entries sit in the base, a sent entry still replaces them, as G1 asks.
- C2. `runner.go:96-97` updates the doc comment of `runRequest`. This is forced by C1, because the old text said the environment held a PATH only.
- C3. `doc.go:196` adds a sentence on the base environment to the package doc. This is forced by C1, because the package doc describes a command's environment.
- C4. `runner_integration_linux_test.go:238-239` adds the `SHELL` and `LANG` expectations. This traces to G2.
- C5. Commit 1d37c9bab moves comment line breaks in `doc.go` and `runner.go` (6 lines changed). It is forced by C1, C2 and C3: it reformats their own comments to the line-break rule and changes nothing else.

**Each decision and the changes that build it:**
- G1: C1, with C2, C3 and C5 forced by it.
- G2: C4.
- G3: no change builds it. A1 supersedes G3, because an added entry wins where it differs from the board entry, so this is not a finding. The change description's `## Design decisions` agrees: it records no farm figures and says the measurement comes later.
- A1: the diff has no farm proof call and no figures in the change description, which matches A1.
- A2: it asks the code for nothing. The test assertions in C4 are present, as A2 describes.

The diff touches only `internal/farmserve/doc.go`, `runner.go` and `runner_integration_linux_test.go`, which is the runner, its doc and its test. No change lacks a decision, and no remaining decision lacks a change.

**Findings:** none.

**Tool calls:** none. My inherited context already held the diff, both commits, the decision record and the change description.

**Throwaway repositories created:** none.
