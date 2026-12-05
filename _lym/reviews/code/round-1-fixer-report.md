---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

F1 to F6 form one group, since their changes chain through `internal/orchengine/prompt_test.go`, `internal/orchengine/prompt.go` and the change description, so they landed in one commit, `ccc7e6fdc`.
A second commit, `3f1bbbcce`, holds the self-check follow-ups.

- **F1:** `launchOrch` (`internal/orchcli/start.go`) passes `roleChanged || inCycle` to `resumeOrch`, where `inCycle` is a recorded phase of clearing, resuming or compacting.
  The stencil, marker and parameters are renamed to `role_reread` / `reread`, and the stencil sentence now covers both causes.
  `TestStart_ResumesTheRecordedSession` gains a `phase` field and a row seeding `PhaseResuming` with `roleCurrent: true`; it expects the prompt to name the role file.
- **F2:** `RenderRoleFile` returns only an error again.
  `RoleFilesChangedSince(path, since)` in `internal/orchengine/prompt.go` reports a role or on-demand file modified after `since`, and true for a zero `since`.
  `relaunchStrand` passes it `st.LaunchedAt`.
  The callers in `resumecontext.go` and `watcher.go` and the tests are updated, and the comments state the launch-time comparison.
  The `roleCurrent` row now seeds `LaunchedAt` after its pre-render; `saveSeedState` saves the whole state, so the field round-trips.
- **F3:** `_lym/landing/summary.md` drops the appended system prompt from the outside-the-repository list and says lym's own `append-system-prompt.txt` is rebuilt at each launch and resume.
  The same file's description of detection, tests and design decisions follows F2 and F5.
  `lym loom validate-description` passes.
- **F4:** the `restart` row of `TestRenderPointers_OneLineNamingTheirPaths` expects `nil`.
- **F5:** `TestRenderRoleFile_ReportsWhetherItWroteAFile` is deleted; the bool it pinned is gone with F2.
- **F6:** the post-loop `RenderRestartPrompt` assertion is removed.

Red-checks, each through `lym gate test ./internal/orchcli -- -run TestStart_ResumesTheRecordedSession`, with the break restored and the gate green again afterwards:
- Disabling `|| inCycle` fails the new `PhaseResuming` row: the prompt names no role file.
- Flipping `After` to `Before` in `RoleFilesChangedSince` fails the default rows: the prompt names the role file where the `roleCurrent` row expects none.

F4 and F6 only remove assertions that the start test covers at the public surface, so they were not red-checked.

## Self-check

- fix-code-correctness: no findings. Noted that a `ModTime().After(since)` that never fires survives, since no row has a role file newer than a non-zero launch; one missing case under the rubric, left as is.
- fix-consistency, LOW: stencil header line 3 said "no reread" unconditionally; fixed, it now says "unless its reread marker is set".
- fix-consistency, LOW: the `restart after a role change` row name was narrower than its parameter; fixed, renamed to `restart asking for a role reread`.
- fix-consistency, LOW: `doc.go` is silent on the restart pointer before and after the fix; the lens counted it a non-finding, no change.
- fix-proposal, LOW: `inCycle` omits `PhaseHandoffRequested` with no explanation; fixed, a comment says a handoff request precedes `/clear`, so the role is still in the context.
- fix-proposal, LOW: the over-ask after a mid-session render that the session read was unrecorded; fixed, the change description's design decisions now state it.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
