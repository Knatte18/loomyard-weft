## Goal

```markdown
## Seen (2026-12-02)

`farm-tmux-tier-fails` found why tmux-tier tests fail in bulk on Septim's farm; neither cause is in the sandbox.
Its report is `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md`.

- A farm run has no `SHELL`, and `lymfarm-run`'s login shell is `/usr/sbin/nologin`, so tmux starts every first pane with `nologin`;
  the pane exits, the session ends and the test's tmux server exits (`no server running`, `server exited unexpectedly`).
- A farm run has no UTF-8 locale, so tmux writes a tab in `-F` output as `_`, and reed's tab-separated pane lists misparse.

Single real-tmux tests through the real farm runner fail, and pass with `SHELL` and `LANG=C.UTF-8` set.

## Work

- In `internal/farmserve/runner.go`, add `SHELL=/bin/sh` and `LANG=C.UTF-8` to the runner's base environment,
  so a sent entry can still override them.
- Pin both in `TestRunnerMode`'s subtest `ACommandGetsTheRunsEnvironmentOverTheSentOne`.
- Prove it on Septim's farm with 1 `lym gate test --tier 2 ./internal/reedengine --host farm` call
  (or the farm choice the build offers), and record the pass and fail counts in the change description.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-02): Farm proof moves to farm-tmux-rest-diagnose

Decision: The run makes no farm proof call before landing. The farm runs the installed lymfarm, not this branch's build, so a call now would measure the old runner. farm-tmux-rest-diagnose, which depends on this task, runs whole tmux-tier packages on the farm after this fix is deployed and records the counts.

Rationale: A proof before landing cannot reach the changed runner, and the follow-up task already holds the farm measurement with a cap.

### Added after Discussion (parent, 2026-12-02): No test seam: the red-first overlay cannot reach the lymfarm binary TestRunnerMode builds

Decision: The red-first gate's base run overlays the base's internal/farmserve files onto the package, but TestRunnerMode tests the runner through a lymfarm binary it builds itself with lymbin.BuildFarm, and that build never sees the overlay, so the base run exercises the fixed runner and passes. The new SHELL and LANG assertions in ACommandGetsTheRunsEnvironmentOverTheSentOne do fail against an unfixed binary, whose runner sets only PATH.

Rationale: The runner's environment is observable only inside the built binary's namespaced run; running RunRunner in-process needs the namespaces, the gateslot pool and a lymtemp root, and testing an extracted environment helper would pin an internal.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
