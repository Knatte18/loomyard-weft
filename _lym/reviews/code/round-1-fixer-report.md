---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Folded the cases as proposed, and also renamed the broad test to TestStandingDenies_RenderedCommandsGrepThePayload, since the proposed name TestShellGuardDenies would be wrong for the Agent rows, which are no shell guard rows."
  - id: F3
    disposition: fixed
---

## Changes

- **F1** (commit `627fbdad1`): the `Interactive` doc in `internal/shuttleengine/spec.go` now says the AskUserQuestion deny is toggleable and the Agent tool deny has no switch, broken at the semicolon onto two lines.
- **F2** (commit `71ae90514`): the three Agent cases are rows of the broad deny command test in `internal/shuttleengine/claudeengine/hookcmd_integration_test.go`, each row carrying a tool name, a tool input and its `standingDeny`.
  `TestAgentWorktreeDeny_RefusesOnlyACallAskingForItsOwnWorktree` is deleted.
  The test is renamed to `TestStandingDenies_RenderedCommandsGrepThePayload`, and the file header and the test's doc comment follow.
  The deleted test's exactly-one-Agent-entry check is already held by `TestBuildSettings_AgentWorktreeGuardAndForkGuard`.
  The Tests bullet of `_lym/landing/summary.md` names the renamed test.
  - Red check: with `agentWorktreeIsolationPattern` altered to `"isolationX"`, the tier1 run of `TestStandingDenies_RenderedCommandsGrepThePayload` failed on `AgentWorktreeIsolation` (empty stdout where the deny JSON was wanted).
    The pattern was restored, and `git status` and `git diff` came back empty.
- **F3** (no commit, a run record): `_lym/landing/summary.md` names the blast radius `hub`; the door line stays `two-way`.
- **Self-check finding**: rewrapped the long line of the new Tests bullet in `_lym/landing/summary.md`.
  `lym loom validate-description` passes after that last edit.

Gate: `lym gate test --tier 0 --tier 1` over `./internal/shuttleengine/claudeengine` and `./internal/shuttleengine` passed on the tree committed as `71ae90514`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (long unbroken line in the Tests bullet of the change description): fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
