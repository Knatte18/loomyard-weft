```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff's affected set (callers, tests, docs, rules, commit messages) for the code-affected-set lens.

**Affected set, per change**

- **`Restrict` now closes inherited descriptors that are not close-on-exec** (`internal/areaengine/restrict_linux.go`):
  - Launcher: `ServeLauncher` gets its socket from `launcherSocket` (`internal/areacli/inside.go:194-212`). `net.FileConn` dups the socket with close-on-exec and closes fd 3 before `Restrict`, so the step leaves the socket open. Covered.
  - Attach client: `becomeAttachClient` (`internal/areacli/attach.go:263-292`) closes its supervisor connection through `defer client.Close()` in `enterAttachScope` before `Restrict`. Its stdio is fds 0–2 (`attach.go:136`). Covered.
  - Logger: the durable sink opens and closes its file on every append (`internal/logger/sink.go:283`), and `areaengine.Env` drops `LYM_LOG_FILE`. No logger descriptor is lost. Covered.
  - Area probes: the `creel-inherit` probe (`internal/areacli/probe_linux_test.go:54-73`) passes fd 3 between two area processes after the restriction, not through `Restrict`. Unaffected.
  - `restrict_other.go:14-17` still refuses with `ErrUnsupported`. Unaffected.
- **Design statement**:
  - `internal/areaengine/doc.go` and `docs/overview.md:1071-1072` are updated.
  - `docs/overview.md:421` and `:708` stay accurate.
  - The doc.go claim is wrong for the launcher; see finding 1.
- **Research index and preamble**: the trials report preamble and `docs/research/README.md` are updated in the same change, as `PATTERN-research-preamble` requires. Covered.
- **Test support**: the `childBodies` and `childEnv` hook in `internal/areaengine/testmain_test.go` matches PATTERN-test-speed's "a child-process body is no test function". `restrict_linux_test.go` names tier 1 and only a platform build term. Covered.
- **`TestArea` start**: `mustRun` is replaced by a direct `exec.CommandContext` run that uses the same `lymTimeout` and the same environment. No other caller is affected. Covered.
- **Commit messages**: the `Root-Cause:` trailer on 83b2608bf names the defect the diff removes. The body's telemetry claim matches the trials report diff. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and the rendered directive declares no PATTERN changes. Covered.

**Findings**

1. **LOW, consistency**: `internal/areaengine/doc.go:30-31` (with `docs/overview.md:1071-1072`) says too much.
   - The doc says "So nothing opened outside the area crosses into it but standard input, output and error", and the overview says "no descriptor opened outside the area carries its rights in".
   - But the launcher keeps its supervisor socket past the restriction. The supervisor opens that socket outside the area (`internal/areaengine/supervisor_linux.go:135-152`), and `launcherSocket` dups it close-on-exec (`internal/areacli/inside.go:200-205`), so `Restrict` leaves it open.
   - The summary's own design note concedes that the launcher keeps its close-on-exec descriptors.
   - Fix: say the step leaves no inherited descriptor in the area except standard input, output and error and the launcher's supervisor socket. Or narrow the claim to what the area's other processes receive.

Throwaway repositories created: none.

Tool calls:
1. Searched the markdown docs for the restriction sequence, and read `restrict_other.go` and the pattern files' descriptor rules, to find doc members of the set the manifest had not read.
2. Searched `docs/overview.md` for its other restriction and attach-client mentions, and the test files for other child-body hooks, to check members outside the diff hunks.
