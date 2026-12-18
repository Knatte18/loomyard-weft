---
verdict: APPROVED
prior:
  - id: R2-F1
    status: resolved
    answer: "D5 names the route, `Confinement.Env`, and the precedence site, the env list passed to `Confinement.LineWithEnv`. The rationale is corrected, and `env.keep` is gone from D1, D2, D5, the PATTERN-language-table constraint and the criteria. The `Confinement.Argv` callers, whose env entries override `Confinement.Env`, pass no session settings."
  - id: R2-F2
    status: resolved
    answer: "D4 and D13 give the resolution's refusals the operator-approval mark through a sentinel of `internal/tenting`, wrapped at `codeRunConfinement`, `reviveLine` and `checkTenterStart`, which are the callers of `tentConfinement`. The D13 criterion pins the refusal kind at tier 0."
  - id: R2-F3
    status: resolved
    answer: "D4's Bound states the planted test result. Its narrowing holds: `internal/gateslot/pool.go` puts `-count=1` first for every tier but one with `TestCache` and without `NoCarry`."
  - id: R2-F4
    status: resolved
    answer: "D6 gives the resolved `PATH` to a launch alone, a revival keeps the pane shell's, the Bound states what a revived session cannot reach, and the revival row stays."
  - id: R2-F5
    status: resolved
    answer: "The `PATH` corners are rows of `TestTentAccount` with one `TestConfinement_Line` row, D2 extends the existing nested-start test, the `env.keep` criterion is dropped, and D4 and D13 name the start's resolution."
  - id: R2-F6
    status: resolved
    answer: "D4 has both creation sites check the value's components beneath `~/.cache/lym-agent/` without following links, `createGoCachesAhead` skips on a failed check, and the Bound agrees."
  - id: R2-F7
    status: resolved
    answer: "D10 recognises the layer-dropped line and keeps the approval way forward beside the new one. That matches tenter v0.13.0 `approval.Check`, which gives the line whether or not the copy sets `required`. A second criterion row covers it."
  - id: R2-F8
    status: resolved
    answer: "D5 gains the Bound the fix offered and the Open-risks line is dropped. The constraint still says the documentation does not cover what a proxy reads under a moved `CARGO_HOME`. rustup's master sources `src/toolchain.rs` and `src/cli/proxy_mode.rs`, read this round at no pinned version, take the toolchain from rustup's own directory and put `$CARGO_HOME/bin` on the child's `PATH`, which does not contradict D5."
---

All eight round-2 findings are resolved.
No new finding reaches `BLOCKING`, which an incremental round requires.

## Rejected

These are below `BLOCKING`, so this round raises none of them as a finding.
Each was checked against the code or the tenter module source.

- D10 quotes tenter's lines as opening `tenter: `, but under lym they open `lym tenter: `.
  tenter replaces the prefix with its command path, as `notEnforcedPrefix` in `internal/tenting/tenting.go` reflects.
  A prefix match built from D10's wording would never fire, and a tier-0 row with a hand-written message would still pass.
- D1 takes `GOCACHE` and `GOMODCACHE` out of `env.set`, and D5 gives them back to the `go` row alone.
  The `none` row, the default `scoper` in `internal/gateslot/template.yaml`, gets no tent settings.
  A `none` hub that runs Go would then build into the private home, and its nested starts could not write the cache.
- No criterion pins that a tent setting wins over a session setting or a tier env entry, which is the rule D5 gained for R2-F1.
  The row D5 names for the TypeScript session setting, `SwitchOffStartsOutsideAnInstalledTenter`, cannot see session settings.
  `internal/hubgeom/geometry_integration_test.go` is where that setting is pinned.
- D6's npmrc refusal is asked of a row in `TestConfinement_CheckProbesReads`, which drives `Confinement.Check` alone.
  The refusal belongs to the caller: `checkStart` in `internal/shuttleengine/tenter.go` words every readable probed path as a credential.
- No criterion covers D4's Codex writable root, and the parity test lists settings without comparing them.
- D2 cites `startTempDir`, which the `tenter-bump-v0-12-0` branch removes.
  Its conclusion still holds, since the stand-in directory stays under lym's temp root.
- The Open-risks line says tenter's `nested-start-private-tmp-dir` is running, while D1 and D10 rest on the v0.13.0 that already carries it.
