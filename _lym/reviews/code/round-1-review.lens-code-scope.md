```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a Goal point of the decision record, and each Goal point to the changes that build it.

**Goal points.** The record has no `Added after Discussion` entries, so the Goal is all there is.
- **G1:** a tented start is refused while the hub's host git policy is missing or not approved, before any agent session starts.
- **G2:** the refusal is `tenting.HostGitRefusal` or says the same thing: which directory, and how the operator installs and approves the policy.
- **G3:** `lym` installs and approves no policy itself.

**Changes and what they trace to:**
- **C1** (`internal/fabricengine/hostgit.go`): adds `HostGitCheck` and `CheckHostGit`, and moves `openHostGitAt` into `openHostGitUnder` with the tenter path and check injected. It traces to G1 and G2, because the check reuses the commit path's `HostGitRefusal` wrapping.
- **C2** (`internal/shuttleengine/tenterreach.go`, `checkHostGit`; `internal/shuttleengine/tenter.go`, the calls in `checkTenterStart` and `reviveLine`): traces to G1. Every start path that leads to a session reaches the check before any pane or strand exists:
  - launch, `open.go` and `relaunch.go` through `launchWithTenter` → `checkSessionStart` → `checkTenterStart`;
  - restart into tenter through `TentingChanged` and `tenterAcceptsRestart` → `checkSessionStart`;
  - revival through `reviveLine`.
- **C3** (`internal/shuttleengine/tenter_test.go` new cases and fixture helpers, `internal/fabricengine/broadhostgit_linux_test.go`, and `internal/shuttleengine/tentingrestart_test.go` in commit 465dc48): forced by C1 and C2. The new cases pin G1 and G2, and the fixture changes keep the existing in-hub cases past the new check.
- **C4** (`docs/overview.md`, `internal/shuttleengine/doc.go`, `internal/fabricengine/doc.go`, the file headers of `tenter.go` and `tenterreach.go`, and `pattern/PATTERN-tent-git-writes.md`): forced by C1 and C2, which would otherwise leave these docs and the rule background stale.
- **C5** (`docs/research/area-trial-sandboxes-round-3.md` outcome, `docs/research/README.md` entry): forced by `PATTERN-research-preamble`, because the change acts on that study (the Goal's `## Seen` cites it).

**Goal points and the changes that build them:**
- **G1:** C1 and C2, pinned by C3.
- **G2:** C1. The missing-policy case returns `HostGitRefusal(configDir)` through `tenting.ForHostGit` (`internal/tenting/hostgit.go:93`). The not-approved case wraps it at `internal/fabricengine/hostgit.go:170`.
- **G3:** the diff adds no install or approve step. Production code only checks and reads, and `InstallHostGitPolicy` is called only from tests.

**Findings:** none. Every change traces to a Goal point or is forced by a traced change, and every Goal point is built.

Tool calls: none.
