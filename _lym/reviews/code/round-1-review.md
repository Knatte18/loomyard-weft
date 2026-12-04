---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/areaengine/protocol.go:106
    summary: "Serve returns on any AcceptUnix error that is not a context cancel, so one transient accept failure such as EMFILE or ECONNABORTED ends Supervise while the area's tree still lives"
    fix: "In Serve's accept loop, test the error from listener.AcceptUnix before returning: when it is a temporary condition (errors.Is against syscall.EMFILE, ENFILE, ECONNABORTED, ENOBUFS or ENOMEM, or a net.Error whose Timeout is true), log it once per episode through logger.Episode, wait a short bounded backoff that also ends on ctx.Done, and continue the loop; return the error only for any other failure. Supervise's `case err := <-served` then keeps the supervisor alive through a transient failure, so the verbs of D9 and D12 keep serving dobby and orphans. Unverified: that a test drives Serve with a failing listener; add no new test for it, since this is a single branch."
    origin: lens:code-correctness
  - id: F2
    severity: LOW
    class: design
    location: internal/areacli/attach.go:84
    summary: "Attach derives the tmux socket path from the attaching shell's os.TempDir, while the ruleset grant comes from the supervisor's own area root, so a shell with another TMPDIR attaches to a path the client's grant does not cover"
    fix: "In internal/areacli/attach.go, stop computing the socket from `lymtemp.AreaRootPath(os.TempDir(), ...)` at line 84. In becomeAttachClient, after enterAttachScope answers, build the socket as `filepath.Join(answer.TmuxSocketDir, filepath.Base(target.socket))` (the base name is the hub key) and pass that to the tmux argv at line 286, so the socket the client dials always lies in the directory the answer's extra RESOLVE_UNIX rule covers. Keep the --socket flag for the file name only, or drop the flag and pass the hub key. Unverified: how `lym area supervise` resolves its own AreaRoot (internal/areacli/geometry.go:203 uses os.TempDir too, and the supervise verb was not read), so confirm that the supervisor's root and the shell's differ only when TMPDIR differs."
    origin: handler
---

### [LOW] Serve ends the supervisor on one transient accept error

**Location:** internal/areaengine/protocol.go:106
**Issue:** `Serve` returns `fmt.Errorf("area: accept a connection to the supervisor: %w", err)` for every accept error that is not a context cancel.
`Supervise` selects on `served` and returns that error, so the supervisor process exits while the launcher, the server and every pane still run.
D3 states that a dead supervisor leaves connects working and its verbs failing until `lym area stop` and `lym area start`, so a momentary descriptor shortage costs the hub its cap-memory, kill-scope, attach-scope and relay verbs.

### [LOW] Attach's socket path follows the host TMPDIR, the grant follows the supervisor's area root

**Location:** internal/areacli/attach.go:84
**Issue:** `Attach` computes the area root with `lymtemp.AreaRootPath(os.TempDir(), os.Getuid(), hubPath)` and hands the client `<root>/tmux-<uid>/<hub key>` as its socket.
The client's extra Landlock grant is `answer.TmuxSocketDir`, which the supervisor builds from its own `cfg.AreaRoot`.
When the attaching shell's `TMPDIR` differs from the one the supervisor was started under, the two roots differ: tmux finds no server at the path, or the connect is refused by the ruleset, and the operator sees a tmux error that names neither cause.
The failure is closed, so nothing runs unrestricted; the defect is a wrong path with a misleading message.
D6 has the attach derive the socket from the area root, which the supervisor's answer already carries.

## Rejected

- code-correctness finding 2 (`MkdirAll` does not tighten an existing state directory): the supervisor socket is created under the default umask, and connecting to a unix socket needs write permission on the socket file, which other users lack; every caller also checks the peer pid against the record before it sends. No path to a reachable defect.
- code-tests finding 1 (NIT, many small subtests in `TestFile` and `TestRuleset`): the lens itself says it is no required change, and the expected values are literals.
- code-tests finding 2 (`namesDirectoryIn` prime restriction untested): a single refusal branch, which the rubric's test-economy rule says gets no test of its own; the broad tier2 `TestArea` subtest `TheRelayRunsOutsideTheAreaAsTheSupervisorsChild` already drives `slack-relay` start and stop.
- code-tests finding 3 (attach state machine has no test below tier2): the plan assigns attach to the one broad tier2 test, and a tier0 test of the race states would be the per-helper test the rubric forbids; the behaviour needs a real user bus.
- code-scope findings 1 and 2: both struck by the lens itself, as traced or forced.

## Coverage note

I read the decision record, the plan overview, the root, `cmd/lym` and `pattern` diffs, all `areaengine` diff parts, and the `areacli` start, stop, attach, geometry, guard and git-credential sources.
The diff pieces for `proc`, `reedengine`, `reedcli`, `slackengine`, `slackcli`, `creelcli`, `hubgeom`, `hubregistry`, `claudeengine`, `codexengine`, `githubclient` and the docs were read by no one in full, so this review makes no claim about them.
The declared PATTERN changes for `PATTERN-closed-area` and `PATTERN-child-processes` land in `PATTERN.md` with the declared text.
No commit of the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
The change description `_lym/landing/summary.md` does not exist, so no merge-danger check applied.
